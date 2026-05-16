# KnowledgeOS

KnowledgeOS is a local-first personal AI knowledge operating system. It runs on a Mac with Docker Compose and lets a user create pages, upload files, ingest sources, import chats, search semantically, traverse graph links, manage career project memory, and expose the knowledge base to local AI agents through MCP.

## What It Does

- Stores all durable user data in Postgres plus local files under `~/KnowledgeOS/` or `LIBRARY_ROOT`.
- Models visible knowledge as `KosObject` rows extended by tables such as `pages`, `assets`, `sources`, `chats`, `projects`, `resume_bullet_sets`, and `interview_story_records`.
- Supports authenticated browser workflows, background ingestion, keyword/vector/hybrid search, graph edges, AI assistant workflows, workspaces, and audited MCP tools.
- Treats Qdrant, Redis, and future graph indexes as rebuildable or transient infrastructure, not canonical storage.

## Quick Links

| Reader | Start Here |
| --- | --- |
| New maintainer | [Getting Started](overview--getting-started) |
| Architecture reviewer | [Architecture](overview--architecture) |
| API consumer | [REST API](api--rest) and [MCP Tools](api--mcp-tools) |
| AI coding agent | [Patterns and Conventions](how-to-contribute--patterns-and-conventions) |
| Operator | [Deployment](deployment) and [Configuration](reference--configuration) |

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
