# Deployment

KnowledgeOS is currently designed for local Docker Compose on Mac.

## Compose Services

| Service | Host Port | Container Port |
| --- | ---: | ---: |
| `web` | `127.0.0.1:3000` | `3000` |
| `api` | `127.0.0.1:8001` | `8000` |
| `postgres` | `127.0.0.1:5433` | `5432` |
| `redis` | `127.0.0.1:6379` | `6379` |
| `qdrant` | `127.0.0.1:6333` and `6334` | `6333` and `6334` |
| `worker` | none | RQ process |

## Commands

```bash
bash scripts/setup.sh
docker compose -f infra/docker-compose.yml up -d
docker compose -f infra/docker-compose.yml logs api
docker compose -f infra/docker-compose.yml down
```

## State

Canonical state is Postgres plus the local library volume. Redis is transient. Qdrant is rebuildable from chunks and embeddings. Backups use `bash scripts/backup.sh`.

Multi-instance/server/cloud deployment is not a shipped target yet; host ports bind to loopback only by design.
