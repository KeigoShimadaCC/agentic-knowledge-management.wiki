# Data Models

Postgres is canonical. `objects` is the base table for knowledge objects, while specialization tables use the same UUID as a foreign-key primary key. Qdrant and local files are rebuildable/derived surfaces.

## Table Map

| Table | ORM model | Primary role | Important fields and constraints |
| --- | --- | --- | --- |
| `users` | `User` | Local account | `email` unique, `password_hash`, `display_name`, soft-delete `deleted_at`. |
| `sessions` | `Session` | Browser sessions | `token_hash` unique, `expires_at`, `last_seen`; raw session token is not stored. |
| `objects` | `KosObject` | Universal object base | UUID PK, `user_id`, `kind`, `title`, `description`, `tags`, `metadata` JSONB via `metadata_`, `is_pinned`, `is_archived`, `ai_generated`, `deleted_at`; indexes on user, kind, deleted, created. |
| `pages` | `Page` | Editable notes | PK/FK to `objects.id`, `content_json`, `content_text`, `word_count`, `version`. |
| `assets` | `Asset` | Uploaded file metadata | PK/FK to `objects.id`, `filename`, `content_type`, `size_bytes`, `sha256`, `storage_path`, `status`, dimensions/duration; indexes `sha256`, `status`. |
| `sources` | `Source` | Ingested source specialization | PK/FK to `objects.id`, enum `source_type`, `url`, optional `asset_id`, `ingestion_status`, `extracted_text`, `page_count`, `thumbnail_path`, `preview_data`, `error_message`; index on ingestion status. |
| `edges` | `Edge` | Graph relationships | UUID PK, `source_id`, `target_id`, `kind`, `weight`, `metadata` JSONB via `metadata_`, `deleted_at`; unique `(source_id, target_id, kind)`. |
| `chunks` | `Chunk` | Search/RAG chunks | UUID PK, `object_id`, `chunk_idx`, `content`, `token_count`, `metadata`, `source_locator`, `content_hash`, `embedding_status`, `embedding_model`, `embedded_at`, `qdrant_point_id`; unique `(object_id, chunk_idx)`. |
| `ingestion_jobs` | `IngestionJob` | Worker job state | `status`, `job_type`, `payload`, `result`, `error`, `attempts`, `max_attempts`, lifecycle timestamps. |
| `agent_runs` | `AgentRun` | AI/agent audit log | `status`, `agent_type`, `input`, `output`, `error`, `model`, token counts, `cost_usd`, start/finish timestamps. |
| `object_revisions` | `ObjectRevision` | Revision history | `object_id`, `rev_num`, `changed_by`, optional `agent_run_id`, `before_snapshot`, `after_snapshot`; unique `(object_id, rev_num)`. |
| `chats` | `Chat` | Imported chat specialization | PK/FK to `objects.id`, `provider`, `raw_storage_path`, `raw_format`, `turn_count`, `parsed_turns`, `content_text`, `metadata`, structured summary fields and hash. |
| `projects` | `Project` | Career project memory | PK/FK to `objects.id`, period dates, role/org/problem/actions/results, `metrics`, `skills`, `status`, `confidence`, extraction provenance. |
| `workspaces` | `Workspace` | Saved pane layouts | UUID PK, `user_id`, `name`, `description`, `layout_json`, `is_pinned`, `last_used_at`, `deleted_at`. |
| `resume_bullet_sets` | `ResumeBulletSet` | Saved generated resume bullets | PK/FK to `objects.id`, `project_id`, role/emphasis/count, `bullets` JSONB, optional `agent_run_id`, `prompt_version`. |
| `interview_story_records` | `InterviewStoryRecord` | Saved generated STAR stories | PK/FK to `objects.id`, `project_id`, `question_type`, `target_role`, `max_words`, `word_count`, `story` JSONB, optional `agent_run_id`. |
| `mcp_connections` | `McpConnection` | Inbound MCP connection registry | Working-tree Phase 12 surface: `transport` check `stdio`/`sse`, command/args/url/env vars, capabilities, enabled, test status, soft delete. Verify branch state before relying on it. |

## Literal Values

| Type | Values | Source |
| --- | --- | --- |
| Object kinds | `page`, `asset`, `note`, `bookmark`, `collection`, `source`, `chat`, `claim`, `task`, `project`, `resume_bullet_set`, `interview_story` | `services/api/app/core/object_kinds.py` |
| Canonical edge kinds | `links_to`, `cites`, `derives_from`, `mentions`, `supports`, `contradicts`, `related_to`, `summarizes`, `belongs_to_project`, `evidence_for`, `created_from` | `services/api/app/core/edge_kinds.py` |
| Legacy edge kinds | `link`, `embed`, `child`, `tag`, `related`, `citation` | `edge_kinds.py` |
| Edge aliases | `link -> links_to`, `related -> related_to`, `citation -> cites` | `edge_kinds.py` |
| Source types | `pdf`, `image`, `video`, `audio`, `youtube`, `web`, `csv`, `file` | `schemas/source.py`, `models/source.py` |
| Asset statuses | `uploading`, `ready`, `error` | `models/asset.py` |
| Index statuses | `not_indexed`, `pending`, `partial`, `done` | `schemas/object.py` |
| Chat providers | `auto`, `chatgpt`, `claude`, `markdown`, `plain_text`, `unknown` | `schemas/chat.py` |
| Chat raw formats | `json`, `md`, `txt` | `schemas/chat.py` |
| Structured summary status | `none`, `previewed`, `applied`, `failed` | `schemas/chat.py` |
| Project status | `active`, `paused`, `completed`, `archived` | `schemas/project.py` |
| Project confidence | `manual`, `ai_extracted`, `verified` | `schemas/project.py` |
| Workspace pane kind | `page`, `source`, `asset`, `chat`, `project` | `schemas/workspace.py` |
| Workspace pane mode | `read`, `edit` | `schemas/workspace.py` |
| Workspace split | `horizontal`, `vertical` | `schemas/workspace.py` |
| Interview question type | `behavioral`, `technical`, `leadership` | `schemas/career_ai.py` |
| Bullet confidence | `high`, `medium`, `low` | `schemas/career_ai.py` |

## Serialization Details

| API field | Persistence field | Notes |
| --- | --- | --- |
| `metadata` | `metadata_` attribute, `metadata` DB column | Used because SQLAlchemy reserves `metadata`. Pydantic uses aliases and serialization aliases. |
| `layout` | `layout_json` | Workspace service maps between Pydantic `WorkspaceLayout` and JSONB persistence. |
| `object.id` | specialization table PK | `pages.id`, `assets.id`, `sources.id`, `chats.id`, `projects.id`, `resume_bullet_sets.id`, and `interview_story_records.id` are also object IDs. |
| `sha256` | `assets.sha256` | Content-addressing helper for uploaded file identity; storage path remains under `LIBRARY_ROOT`. |
| `qdrant_point_id` | `chunks.qdrant_point_id` | Links relational chunks to vector points; Qdrant can be rebuilt from Postgres chunks. |

## Schema Files

| Domain | Schema file |
| --- | --- |
| Common envelopes | `services/api/app/schemas/common.py` |
| Auth | `services/api/app/schemas/auth.py` |
| Objects/pages/assets/sources/edges/chunks | `object.py`, `page.py`, `asset.py`, `source.py`, `edge.py`, `search.py` |
| AI and inline AI | `ai.py`, `inline_ai.py`, `career_ai.py` |
| Chats | `chat.py` |
| Projects/career artifacts | `project.py`, `career_artifacts.py` |
| Workspaces | `workspace.py` |
| MCP connections | `mcp_connection.py` |

Migrations live under `services/api/alembic/versions`. The visible working tree contains 11 migration files, from `0001_initial_schema.py` through `0011_mcp_connections.py`.
