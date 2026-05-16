# Runbooks

These runbooks are symptom-driven operating guides for local KnowledgeOS maintenance. They assume the documented local-first deployment model from [Deployment](deployment): Docker Compose services, Postgres as canonical state, `LIBRARY_ROOT` as canonical file state, Redis/RQ for jobs, and Qdrant as rebuildable vector state.

| Runbook | Use when |
| --- | --- |
| [Restore and Backup](runbooks--restore-backup) | You need to create or reason about backups, restore boundaries, or canonical state. |
| [Reindex Search](runbooks--reindex-search) | Search is stale, Qdrant was reset, chunks are missing, or `embeddings_used=false` is unexpected. |
| [Debug AI Disabled](runbooks--debug-ai-disabled) | AI endpoints return `ai_disabled`, malformed AI output, or missing `agent_runs`. |
| [Recover Worker Ingestion](runbooks--recover-worker-ingestion) | Source ingestion is stuck, failed, or not producing extracted text. |
| [MCP Tool Failures](runbooks--mcp-tool-failures) | MCP tools do not list, write tools are rejected, auth fails, or smoke checks fail. |

## First Checks

```bash
docker compose -f infra/docker-compose.yml ps
curl -sf http://127.0.0.1:8001/api/v1/health
docker logs kos-api
docker logs kos-worker
```

Do not hard-delete user data while debugging. Prefer backup, restore, reindex, retry, and soft-delete paths.
