# Apps and Runtime Surfaces

KnowledgeOS has four primary runtime surfaces plus local scripts.

| Surface | Use when | Entry point | Main files |
| --- | --- | --- | --- |
| [Web App](apps--web) | Running the product UI | `pnpm dev` or Docker `web` service | `apps/web/src/app`, `apps/web/src/components`, `apps/web/src/lib/api.ts` |
| [API Server](apps--api) | Serving REST, auth, AI, DB-backed behavior | `uv run uvicorn app.main:app --reload --port 8000` or Docker `api` service | `services/api/app/main.py`, `services/api/app/api/v1`, `services/api/app/services` |
| [Worker](apps--worker) | Processing ingestion/indexing jobs | `rq worker kos-ingest --url $REDIS_URL` | `services/worker/kos_worker`, `services/api/app/services/reindex_service.py` |
| [MCP Server](apps--mcp) | Exposing KnowledgeOS to AI clients through MCP | `kos-mcp` with `MCP_ENABLED=true` | `services/mcp/kos_mcp` |
| [Scripts](apps--scripts) | Local setup, backup, smoke checks, reindex | `bash scripts/setup.sh`, `bash scripts/backup.sh`, `python scripts/reindex.py`, `python scripts/mcp_smoke.py` | `scripts/` |
