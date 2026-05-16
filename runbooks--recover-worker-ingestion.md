# Recover Worker Ingestion Runbook

## Symptom

A source stays `pending` or `running`, shows `ingestion_status="error"`, has no `extracted_text`, or search cannot find newly imported source content.

## Likely Causes

| Cause | Signal |
| --- | --- |
| Worker is down | `kos-worker` container stopped or logs absent. |
| Redis is unavailable | Jobs cannot enqueue or be consumed. |
| Extractor failed | `sources.error_message` and `ingestion_jobs.error` are set. |
| File missing from `LIBRARY_ROOT` | File-backed extractor cannot read the asset. |
| URL blocked by SSRF policy | URL-backed source creation/fetch rejects host/scheme/address. |
| Qdrant/embedding failed after extraction | Source text exists but search vectors are missing. |

## Commands to Verify

```bash
docker compose -f infra/docker-compose.yml ps
docker logs kos-worker
docker logs kos-api
```

Filter sources through the API when logged in:

```bash
curl -s 'http://127.0.0.1:8001/api/v1/sources?ingestion_status=error' --cookie 'kos_session=...'
```

## Source Files to Inspect

| File | Why |
| --- | --- |
| `services/api/app/services/source_service.py` | Source creation, job creation, queue name `kos-ingest`. |
| `services/worker/kos_worker/tasks.py` | `ingest_source`, source/job status transitions, reindex enqueue. |
| `services/worker/kos_worker/extractors/*` | Source-type parser behavior. |
| `services/api/app/core/url_safety.py` | Web URL SSRF policy. |
| `tests/worker/test_*_extractor.py` | Expected extractor behavior. |

## Safe Fix Path

1. Confirm Redis and worker are running.
2. Inspect `docker logs kos-worker` for the first extractor error.
3. Check whether the source is file-backed or URL-backed.
4. For file-backed sources, verify the asset file still exists under `LIBRARY_ROOT`.
5. For URL-backed sources, verify the URL is HTTP(S), globally routable, and not a blocked local/metadata host.
6. After fixing the root cause, create a fresh ingestion job or re-create the source through normal API/UI paths.
7. Run targeted search reindex if extraction succeeded but search is stale.

## Unsafe Actions to Avoid

| Avoid | Reason |
| --- | --- |
| Manually marking failed sources `ready` | It hides extraction failure without producing content. |
| Bypassing `validate_safe_http_url` | It weakens SSRF protection. |
| Deleting source/object rows directly | It bypasses soft-delete and graph/index cleanup expectations. |

## Related Tests

```bash
cd tests && PYTHONPATH=../services/api uv run pytest api/test_sources.py -v
cd tests && PYTHONPATH=../services/api:../services/worker uv run pytest worker/ -v
```

Related pages: [Sources and Ingestion](systems--sources-and-ingestion), [Ingestion Extractors](sources--ingestion-extractors), [Reindex Search](runbooks--reindex-search).
