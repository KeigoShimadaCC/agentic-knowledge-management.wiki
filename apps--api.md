# API Server

The API server is a FastAPI service in `services/api/app`. It owns authentication, REST routes, business services, SQLAlchemy models, Alembic migrations, AI orchestration, search coordination, and local file metadata.

## Run Commands

| Command | Use |
| --- | --- |
| `cd services/api && uv run uvicorn app.main:app --reload --port 8000` | Run API directly on port 8000. |
| `docker compose -f infra/docker-compose.yml up -d api` | Run API in Compose on host port 8001. |
| `cd services/api && uv run alembic upgrade head` | Apply DB migrations. |
| `cd services/api && uv run ruff check .` | Lint API package. |
| `cd services/api && uv run ruff format .` | Format API package. |
| `cd tests && PYTHONPATH=../services/api uv run pytest api/ unit/ -v` | Run API/unit tests from test project. |

## Lifecycle

Docker starts the API by running Alembic migrations and then Uvicorn reload:

```bash
uv run alembic upgrade head
uv run uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```

The service depends on Postgres, Redis, and Qdrant in Compose. Postgres plus `LIBRARY_ROOT` are canonical; Redis queues jobs and Qdrant stores rebuildable vectors.

## Source Map

| Layer | Files |
| --- | --- |
| App setup | `services/api/app/main.py` |
| Router composition | `services/api/app/api/v1/router.py` |
| REST routers | `services/api/app/api/v1/*.py` |
| Schemas | `services/api/app/schemas/*.py` |
| ORM models | `services/api/app/models/*.py` |
| Business logic | `services/api/app/services/*_service.py` |
| DB session/base | `services/api/app/db/session.py`, `db/base.py` |
| Config | `services/api/app/config.py` |
| Search clients | `services/api/app/search/*` |
| AI client/prompts | `services/api/app/ai/client.py`, `ai/prompts.py`, service-level prompt files |
| Security helpers | `services/api/app/core/security.py`, `deps.py`, `rate_limit.py`, `url_safety.py`, `redaction.py` |

## Logging and Debugging

FastAPI/Uvicorn logs request and application errors to stdout. Docker keeps JSON logs with `max-size: 10m` and `max-file: 3`. Use `docker logs kos-api` for container runs. Most API failures should be debugged from router -> service -> model/migration order; test failures before collection often route through `tests/api/conftest.py`.

## Modification Entry Points

Keep routers thin and put behavior in `services/api/app/services`. Add or change persistence through models plus Alembic migrations. Add schema fields before frontend/client changes. For user-visible behavior, update tests in `tests/api` and docs in `docs/API.md` or this wiki.
