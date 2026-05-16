# Primitives and Data Types

KnowledgeOS primitives are the small domain contracts that appear across API schemas, database rows, frontend types, tests, and MCP tools.

| Primitive | Why it matters | Details |
| --- | --- | --- |
| `KosObject` | Every first-class item starts here | See [KosObject](primitives--kosobject). |
| Specialized object rows | Pages, sources, assets, chats, projects, career artifacts share object IDs | See [Data Models](reference--data-models). |
| `Edge` | Knowledge graph, citations, project evidence, structured chat links | See [Edges](primitives--edges). |
| `Chunk` | Search/RAG indexing unit | See [Chunks](primitives--chunks). |
| `Session` | Browser auth state | See [Sessions and Audit](primitives--sessions-and-audit). |
| `AgentRun` | AI/MCP/write provenance | See [Sessions and Audit](primitives--sessions-and-audit). |
| `WorkspaceLayout` | Saved multi-pane UI shape | `version`, `split`, `panes`, `active_pane_id`. |
| `StructuredChatSummary` | AI summary apply contract | Decisions, questions, tasks, claims, concepts, suggested links. |
| Career artifacts | Saved resume bullets and STAR stories | See [Career Artifacts](primitives--career-artifacts). |

## ID Conventions

Objects use UUIDs. Specialization rows such as `pages.id`, `sources.id`, `projects.id`, `resume_bullet_sets.id`, and `interview_story_records.id` are also object IDs. Chunks, sessions, agent runs, revisions, ingestion jobs, workspaces, and edge records have their own UUIDs.

## Alias Conventions

SQLAlchemy reserves `metadata`, so model attributes use `metadata_` while database columns and API JSON expose `metadata`.
