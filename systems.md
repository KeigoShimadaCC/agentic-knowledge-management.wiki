# Systems

| System | Primary Files | Composes With |
| --- | --- | --- |
| Auth and sessions | `api/v1/auth.py`, `core/security.py`, `models/session.py` | Browser cookie, user scoping, MCP fallback auth |
| Object model | `models/object.py`, `core/object_kinds.py`, `services/object_service.py` | Pages, assets, sources, chats, projects, career artifacts |
| Sources and ingestion | `api/v1/sources.py`, `source_service.py`, `kos_worker/tasks.py` | Assets, Redis/RQ, extractors, chunks |
| Search and indexing | `search_service.py`, `chunk_service.py`, `search/*`, Qdrant | Pages, sources, chats, claims/tasks, career artifacts |
| Graph | `models/edge.py`, `edge_service.py`, `core/edge_kinds.py` | Citations, backlinks, related objects, project evidence |
| AI workflows | `api/v1/ai.py`, `ai/client.py`, `services/ai_service.py` | OpenAI, search, agent audit, revisions |
| Chat import | `chat_parser.py`, `chat_storage.py`, `chat_structured_service.py` | Library files, AI summary, graph extraction |
| Workspaces | `models/workspace.py`, `workspace_service.py`, web workspace components | Saved layout, side panes, scoped AI/search |
| Career memory | `project_service.py`, `career_ai_service.py`, `career_artifact_service.py` | Projects, evidence edges, AI generation, MCP tools |
| Audit/revisions | `agent_run_service.py`, `revision_service.py`, `audited_write_service.py` | AI and MCP writes |
