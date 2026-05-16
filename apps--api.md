# API Server

The API server is FastAPI in `services/api/app`. It owns authentication, validation, persistence, and all application writes.

## Run Commands

```bash
cd services/api
uv run uvicorn app.main:app --reload --port 8000
uv run ruff check .
uv run ruff format --check .
```

Docker Compose runs it on container port `8000` and publishes host `127.0.0.1:8001`.

## Router Map

| Router | Prefix | File |
| --- | --- | --- |
| Auth | `/api/v1/auth` | `api/v1/auth.py` |
| Health | `/api/v1/health` | `api/v1/health.py` |
| Objects | `/api/v1/objects` | `api/v1/objects.py` |
| Pages | `/api/v1/pages` | `api/v1/pages.py` |
| Assets | `/api/v1/assets` | `api/v1/assets.py` |
| Sources | `/api/v1/sources` | `api/v1/sources.py` |
| Edges | `/api/v1/edges` | `api/v1/edges.py` |
| Search | `/api/v1/search` | `api/v1/search.py` |
| AI | `/api/v1/ai` | `api/v1/ai.py` |
| Chats | `/api/v1/chats` | `api/v1/chats.py` |
| Projects | `/api/v1/projects` | `api/v1/projects.py` |
| Workspaces | `/api/v1/workspaces` | `api/v1/workspaces.py` |
| Career artifacts | mixed project/artifact paths | `api/v1/career_artifacts.py` |

## Lifecycle

`app.main` creates the Qdrant collection if reachable, optionally seeds demo examples, registers CORS, and mounts the `/api/v1` router.
