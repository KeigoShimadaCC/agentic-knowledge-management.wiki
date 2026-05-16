# Scripts

| Script | Purpose |
| --- | --- |
| `scripts/setup.sh` | Creates `~/KnowledgeOS/library`, `tmp`, `exports`, `backups`, `logs`, `data/kuzu`; copies `infra/.env.example` to `infra/.env`. |
| `scripts/backup.sh` | Writes `postgres.dump`, `library.tar.gz`, and best-effort Qdrant snapshot metadata under `~/KnowledgeOS/backups/<timestamp>`. |
| `scripts/reindex.py` | Enqueues one or all object reindex jobs. |
| `scripts/mcp_smoke.py` | End-to-end smoke for MCP read/write behavior against a reachable API and DB. |
| `scripts/run_tests.sh` | Runs API and unit pytest with `PYTHONPATH=services/api`. |

## Reindex Examples

```bash
PYTHONPATH=services/api:services/worker uv run python scripts/reindex.py --all
PYTHONPATH=services/api:services/worker uv run python scripts/reindex.py <object-uuid>
```

## Backup Example

```bash
bash scripts/backup.sh
```

Postgres plus `library.tar.gz` are canonical. Qdrant output is optional because it is rebuildable.
