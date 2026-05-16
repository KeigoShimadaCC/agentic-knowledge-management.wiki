# Worker

The worker is the background processor for ingestion and search reindexing. It lives in `services/worker/kos_worker` and runs an RQ worker for the Redis queue `kos-ingest`.

## Run Command

Docker Compose runs:

```bash
.venv/bin/rq worker kos-ingest --url $REDIS_URL
```

Native entry point:

```bash
PYTHONPATH=services/api:services/worker uv run python -m kos_worker.worker
```

## Responsibilities

| Function | File | Purpose |
| --- | --- | --- |
| `ingest_source` | `tasks.py` | Claim ingestion job, run extractor, update source status. |
| `reindex_object` | `tasks.py` | Chunk one object and embed/upsert chunks. |
| `reindex_all_objects` | `tasks.py` | Enqueue all non-deleted indexable objects. |
| `embed_and_upsert_chunks` | `indexer.py` | Sync wrapper around embedding and Qdrant writes. |
| `run_extractor` | `extractors/__init__.py` | Dispatch by `source.source_type`. |

Worker code uses sync SQLAlchemy through `kos_worker/db.py`; it rewrites asyncpg URLs to psycopg2 URLs.
