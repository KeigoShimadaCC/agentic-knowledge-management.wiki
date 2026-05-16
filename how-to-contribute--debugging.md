# Debugging

| Symptom | First Checks |
| --- | --- |
| API cannot connect to DB | Confirm Compose is up; host Postgres is `127.0.0.1:5433`, container Postgres is `postgres:5432`. |
| MCP cannot reach API | Check `MCP_API_BASE_URL`; host-side Compose default is `http://127.0.0.1:8001`. |
| AI endpoint returns 503 | `OPENAI_API_KEY` is absent or intentionally disabled. |
| Hybrid search lacks vector scores | Embeddings disabled or Qdrant unavailable; keyword fallback is expected. |
| Source stuck pending | Check `kos-worker`, Redis, `ingestion_jobs`, and worker logs. |
| E2E writes to real data | Stop and verify `LIBRARY_ROOT=$PWD/tests/e2e/.tmp/library`. |
| Ruff/uv cache issue | Use repo-local `.venv` when available or set `UV_CACHE_DIR` to a writable temp path. |
| Playwright waits for app | `tests/e2e/playwright.config.ts` expects a reachable app at `http://localhost:3000`; it does not boot the app itself. |

Use `docker compose -f infra/docker-compose.yml logs <service>` for Compose logs.
