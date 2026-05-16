# Deployment

The documented deployment mode is local Docker Compose plus direct developer processes. Treat cloud/public deployment as future work unless the repo adds explicit production manifests.

## Local Compose

```bash
bash scripts/setup.sh
docker compose -f infra/docker-compose.yml up -d
```

| Service | Container | Host URL/port |
| --- | --- | --- |
| Web | `kos-web` | `http://127.0.0.1:3000` |
| API | `kos-api` | `http://127.0.0.1:8001` |
| Postgres | `kos-postgres` | `127.0.0.1:5433` |
| Redis | `kos-redis` | `127.0.0.1:6379` |
| Qdrant | `kos-qdrant` | `127.0.0.1:6333`, `127.0.0.1:6334` |
| Worker | `kos-worker` | no public port |

The API healthcheck calls `http://localhost:8000/api/v1/health` inside the container. The web container uses `NEXT_PUBLIC_API_URL=http://localhost:8001` for host-browser calls.

## Direct Developer Mode

| Surface | Command |
| --- | --- |
| Web | `pnpm dev` |
| API | `cd services/api && uv run uvicorn app.main:app --reload --port 8000` |
| API migrations | `cd services/api && uv run alembic upgrade head` |
| MCP | `cd services/mcp && MCP_ENABLED=true uv run kos-mcp` |
| Tests | `pnpm typecheck`, `pnpm lint`, `cd tests && PYTHONPATH=../services/api uv run pytest api/ unit/ -v` |

## State

| State | Canonical? | Location |
| --- | --- | --- |
| Relational data | Yes | Postgres |
| Uploaded/raw/extracted files | Yes | `LIBRARY_ROOT` / Docker `library-data` bind mount |
| Search chunks | Yes for relational chunk rows | Postgres `chunks` |
| Vectors | Rebuildable | Qdrant collection `knowledgeos_chunks` by default |
| Queue state | Ephemeral/retryable | Redis/RQ |
| Frontend build artifacts | Rebuildable | Next.js output |

## Logs and Health

Docker uses `json-file` logs with `max-size: 10m`, `max-file: 3`. Use `docker logs kos-api`, `docker logs kos-worker`, and `docker logs kos-web`. Health exists for Postgres, Redis, Qdrant, API, and web dependency sequencing through Compose.

## Multi-Instance Notes

No production HA plan is documented. If multiple API or worker instances are added, verify RQ job idempotency, migration ordering, Qdrant collection creation, local `LIBRARY_ROOT` sharing, session cookie settings, and backup/restore behavior.

## Releases

There is no release automation documented beyond git history and CI/test commands. Use focused commits, update `PROGRESS.md`, run verification gates, and publish wiki/docs changes separately from app-code changes when possible.
