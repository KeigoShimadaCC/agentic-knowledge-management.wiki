# Overview

KnowledgeOS is a local-first knowledge base with an agent-ready architecture. The browser app is the primary user surface; FastAPI is the state boundary; Postgres and the local library are canonical; Redis, Qdrant, and workers provide derived processing and retrieval.

## Main Capabilities

| Capability | Implementation |
| --- | --- |
| Pages and editor | Next.js routes under `/app/pages`, Tiptap editor, debounced autosave |
| Assets and sources | `POST /api/v1/assets/upload`, `sources` objects, RQ extraction jobs |
| Search | Keyword FTS/ILIKE, Qdrant vector search, hybrid score merge |
| Graph | Typed Postgres `edges`, backlinks, related traversal depth 1-2 |
| AI workflows | Summarize, extract claims/tasks, suggest links, Q&A, triage, project extraction, resume bullets, interview stories |
| Chat import | ChatGPT JSON, Claude/Markdown, plain text, structured summary preview/apply |
| Workspaces | Saved `workspaces.layout_json`, resizable multi-pane frontend |
| MCP | `kos-mcp` stdio server with 14 read tools and 14 gated write tools |

## Tech Stack

| Layer | Technology |
| --- | --- |
| Frontend | Next.js 14, React 18, Tailwind CSS, Tiptap, Radix UI, SWR |
| API | FastAPI, SQLAlchemy 2 async, Pydantic v2, Alembic |
| Workers | Python 3.12, Redis, RQ, psycopg2, extractor modules |
| Storage | Postgres 16, local filesystem under `LIBRARY_ROOT`, Qdrant |
| Agent interface | Local stdio MCP server `kos-mcp` over internal-token API calls |
| AI | OpenAI through `OPENAI_API_KEY`; AI features fail closed when disabled |
| Deployment | Docker Compose with loopback-only published ports |

## Project Shape

| Area | Path |
| --- | --- |
| Web UI | `apps/web/src` |
| API service | `services/api/app` |
| Worker service | `services/worker/kos_worker` |
| MCP service | `services/mcp/kos_mcp` |
| API/unit/worker tests | `tests/api`, `tests/unit`, `tests/worker` |
| E2E tests | `tests/e2e` |
| Runtime infra | `infra/docker-compose.yml`, `infra/Dockerfile.*` |
| Project docs | `docs/`, `project-phases/`, `PROGRESS.md` |
