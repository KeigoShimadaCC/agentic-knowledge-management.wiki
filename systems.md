# Systems and Internals

KnowledgeOS composes a local-first web app, FastAPI service, Postgres domain model, file library, Redis/RQ worker, Qdrant vector index, and MCP automation surface.

| Subsystem | Page | Owns |
| --- | --- | --- |
| Object model | [Object Model](systems--object-model) | `objects` base table, object kinds, soft delete, specialization mapping. |
| Sources/ingestion | [Sources and Ingestion](systems--sources-and-ingestion) | Source creation, extractors, ingestion job state, local library files. |
| Search/indexing | [Search and Indexing](systems--search-and-indexing) | Chunking, keyword/vector/hybrid search, Qdrant fallback. |
| Graph | [Graph](systems--graph) | Edges, backlinks, related traversal, citations/evidence links. |
| AI workflows | [AI Workflows](systems--ai-workflows) | Summaries, extraction, triage, answers, inline editor AI, agent audit. |
| Chat import | [Chat Import](systems--chat-import) | Chat parsing, raw storage, structured summaries, apply workflow. |
| Career memory | [Career Memory](systems--career-memory) | Projects, evidence, generated resume bullets and interview stories. |
| Workspaces | [Workspaces](systems--workspaces) | Multi-pane saved layouts and pane validation. |
| Auth/sessions | [Auth and Sessions](systems--auth-and-sessions) | Local auth, cookies, session hashes, current user dependency. |
| Audit/revisions | [Audit and Revisions](systems--audit-and-revisions) | `agent_runs`, `object_revisions`, AI/write provenance. |
| Frontend UX | [Frontend UX](systems--frontend-ux) | Next.js routes, UI primitives, hooks, MSW-backed tests. |

```mermaid
flowchart TB
  Web[Next.js web] --> API[FastAPI API]
  MCP[MCP server] --> API
  API --> PG[(Postgres)]
  API --> FS[LIBRARY_ROOT]
  API --> Redis[(Redis)]
  Redis --> Worker[RQ worker]
  Worker --> PG
  Worker --> FS
  API --> Q[(Qdrant)]
  Worker --> Q
  API --> OpenAI[OpenAI APIs]
```
