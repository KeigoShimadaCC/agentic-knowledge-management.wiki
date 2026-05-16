# Debugging

Start with the layer that owns the symptom, then follow the data boundary.

## Runbooks

| Symptom | Check |
| --- | --- |
| API cannot connect to DB | Confirm Compose Postgres is healthy on `127.0.0.1:5433`; check `DATABASE_URL`; run Alembic upgrade. |
| API test fails before collection | Inspect `tests/api/conftest.py`, dependency imports, and unresolved merge conflicts in service files. |
| Login/current user fails | Check `sessions` table, cookie presence, `COOKIE_SECURE`, and `services/api/app/core/deps.py`. |
| Upload succeeds but source does not ingest | Check Redis, `kos-worker` logs, `ingestion_jobs`, and `sources.error_message`. |
| Search misses expected content | Check object has text, chunks exist, embedding status, Qdrant availability, and `scripts/reindex.py`. |
| Hybrid search reports no vectors | Check `OPENAI_API_KEY`, `QDRANT_URL`, `QDRANT_COLLECTION`, and chunk embedding status. |
| AI endpoint fails | Check `OPENAI_API_KEY`, model settings, `agent_runs.error`, and service prompt parsing. |
| MCP server exits immediately | Set `MCP_ENABLED=true`. |
| MCP write tool rejected | Set `MCP_ALLOW_WRITE_TOOLS=true`, ensure tool is in `MCP_ALLOWED_TOOLS`, and provide internal token if API requires it. |
| Frontend points to wrong API | Check `NEXT_PUBLIC_API_URL`; Docker browser value should be `http://localhost:8001`. |
| Playwright waits forever | Ensure the web app is already running at `http://localhost:3000`; E2E config does not boot it. |

## Useful Commands

```bash
docker compose -f infra/docker-compose.yml ps
docker logs kos-api
docker logs kos-worker
docker logs kos-web
curl -sf http://127.0.0.1:8001/api/v1/health
```

Do not resolve debugging by hard-deleting user data. Prefer restore/reindex paths and preserve `LIBRARY_ROOT` files.
