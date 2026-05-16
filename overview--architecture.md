# Architecture

KnowledgeOS is organized around a strict state boundary: browser and MCP clients call the API, the API owns application writes, workers process queued jobs, and Postgres plus local files remain canonical.

```mermaid
flowchart LR
  Browser[Next.js web app] -->|kos_session cookie| API[FastAPI /api/v1]
  MCP[MCP clients] -->|stdio| KOSMCP[kos-mcp]
  KOSMCP -->|X-KOS-Internal-Token| API
  API --> PG[(Postgres)]
  API --> FS[(LIBRARY_ROOT)]
  API --> Redis[(Redis)]
  API --> Qdrant[(Qdrant)]
  Redis --> Worker[RQ worker kos-ingest]
  Worker --> PG
  Worker --> FS
  Worker --> Qdrant
```

## Request Lifecycle

```mermaid
sequenceDiagram
  participant U as Browser
  participant W as Next.js
  participant A as FastAPI
  participant P as Postgres
  participant R as Redis
  participant Q as Worker
  U->>W: User action
  W->>A: /api/v1 request with kos_session
  A->>P: Validate session and write/read state
  A-->>R: Enqueue ingestion or reindex when needed
  R-->>Q: RQ job
  Q->>P: Update source/chunk/index state
  A-->>W: JSON response
```

## Module Map

| Module | Responsibility |
| --- | --- |
| `apps/web/src/app` | Next.js routes and protected app layout |
| `apps/web/src/components` | Editor, search, graph, workspace, project, auth, and UI components |
| `apps/web/src/lib/api.ts` | Browser API client functions |
| `services/api/app/api/v1` | REST routers under `/api/v1` |
| `services/api/app/services` | Business logic and write coordination |
| `services/api/app/models` | SQLAlchemy ORM tables |
| `services/api/app/schemas` | Pydantic request/response contracts |
| `services/worker/kos_worker` | RQ worker, extractors, reindex jobs |
| `services/mcp/kos_mcp` | MCP server, tool registry, API client, redaction |

## Key Design Decisions

- API routes stay thin; service modules own business logic.
- `objects` is the universal base table; specialization tables use the same UUID primary key.
- Soft delete is the default deletion model for user-owned data.
- Agent and AI writes produce `agent_runs` and, for object mutations, `object_revisions`.
- Qdrant vectors and Redis queues are derived/transient; Postgres plus local files are canonical.
