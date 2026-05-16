# Apps

KnowledgeOS has five runnable or operational surfaces.

| Surface | Entry Point | Use It For |
| --- | --- | --- |
| Web app | `apps/web`, `pnpm -F @kos/web dev` | Browser UI for pages, assets, sources, search, workspaces, projects, chats, and inbox. |
| API server | `services/api/app/main.py` | Auth, CRUD, search, AI, ingestion enqueue, internal MCP auth. |
| Worker | `services/worker/kos_worker/worker.py` | RQ extraction and reindex jobs on `kos-ingest`. |
| MCP server | `services/mcp/kos_mcp/server.py`, script `kos-mcp` | Local AI-agent interface over stdio. |
| Scripts | `scripts/*.sh`, `scripts/*.py` | Setup, backup, reindex, MCP smoke, API test helper. |

Use Docker Compose for the integrated local runtime. Use native commands when changing one subsystem and wanting faster feedback.
