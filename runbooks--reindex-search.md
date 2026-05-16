# Reindex Search Runbook

## Symptom

Search misses recently changed content, hybrid search unexpectedly reports `embeddings_used=false`, chunks are stale, or Qdrant was reset.

## Likely Causes

| Cause | Signal |
| --- | --- |
| Redis/RQ unavailable | Reindex jobs are not consumed. |
| Worker not running | `kos-worker` logs are quiet or errors repeat. |
| Qdrant unavailable | Vector search fails, but keyword search may still work. |
| Missing `OPENAI_API_KEY` | Embedding/AI paths cannot create vectors. |
| Object has no extracted/plain text | Chunks are empty or not useful. |

## Commands to Verify

```bash
docker compose -f infra/docker-compose.yml ps
docker logs kos-worker
curl -sf http://127.0.0.1:6333/collections
PYTHONPATH=services/api:services/worker uv run python scripts/reindex.py --all
```

To reindex one object:

```bash
PYTHONPATH=services/api:services/worker uv run python scripts/reindex.py <object-uuid>
```

## Source Files to Inspect

| File | Why |
| --- | --- |
| `scripts/reindex.py` | CLI behavior for all-object or targeted reindex. |
| `services/worker/kos_worker/tasks.py` | `reindex_object`, `reindex_all_objects`, queue name `kos-ingest`. |
| `services/api/app/services/reindex_service.py` | API-side enqueue behavior and failure logging. |
| `services/api/app/services/chunk_service.py` | Chunk creation/status. |
| `services/api/app/search/qdrant_client.py` | Qdrant collection and point operations. |
| `services/api/app/services/search_service.py` | Keyword/vector/hybrid merge behavior. |

## Safe Fix Path

1. Confirm Postgres, Redis, Qdrant, API, and worker are running.
2. Run targeted reindex for one affected object if the object ID is known.
3. Run `scripts/reindex.py --all` only when broad staleness is suspected.
4. Watch `docker logs kos-worker` for extractor or embedding failures.
5. Verify with `GET /api/v1/objects/{object_id}/index-status` and a search query.

## Unsafe Actions to Avoid

| Avoid | Reason |
| --- | --- |
| Editing chunk rows manually | `chunk_object` and reindex paths own chunk consistency. |
| Treating Qdrant loss as canonical data loss | Vectors are rebuildable from Postgres chunks. |
| Running all-object reindex repeatedly while worker is failing | It can pile up duplicate queue pressure. |

## Related Tests

```bash
cd tests && PYTHONPATH=../services/api uv run pytest api/test_search.py -v
cd tests && PYTHONPATH=../services/api:../services/worker uv run pytest worker/ -v
```

Related pages: [Search and Indexing](systems--search-and-indexing), [Configuration](reference--configuration).
