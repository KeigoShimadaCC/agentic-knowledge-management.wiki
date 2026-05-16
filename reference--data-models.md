# Data Models

| Table | ORM Model | Purpose |
| --- | --- | --- |
| `users` | `User` | Local accounts. |
| `sessions` | `Session` | Hashed browser session tokens. |
| `objects` | `KosObject` | Universal knowledge object base. |
| `pages` | `Page` | Tiptap JSON, plain text, version. |
| `assets` | `Asset` | Uploaded original file metadata. |
| `sources` | `Source` | Ingested source status and extraction metadata. |
| `edges` | `Edge` | Typed graph relationships. |
| `chunks` | `Chunk` | Search/RAG chunks and embedding metadata. |
| `ingestion_jobs` | `IngestionJob` | Worker job state. |
| `agent_runs` | `AgentRun` | AI/agent audit log. |
| `object_revisions` | `ObjectRevision` | Before/after object snapshots. |
| `chats` | `Chat` | Imported chat specialization. |
| `projects` | `Project` | Career project memory. |
| `workspaces` | `Workspace` | Saved multi-pane layouts. |
| `resume_bullet_sets` | `ResumeBulletSet` | Saved generated resume bullets. |
| `interview_story_records` | `InterviewStoryRecord` | Saved generated STAR stories. |

Migrations currently run from `0001_initial_schema.py` through `0010_add_pg_trgm_index.py` in the committed main branch.
