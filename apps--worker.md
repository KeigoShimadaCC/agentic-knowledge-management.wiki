# Worker

The worker package in `services/worker/kos_worker` handles ingestion and indexing work outside the request/response path. It uses RQ with Redis queue `kos-ingest`.

## Run Commands

| Command | Use |
| --- | --- |
| `docker compose -f infra/docker-compose.yml up -d worker` | Run the Compose worker. |
| `cd tests && PYTHONPATH=../services/api:../services/worker uv run pytest worker/ -v` | Run worker extractor tests. |

Docker starts the worker with:

```bash
.venv/bin/rq worker kos-ingest --url $REDIS_URL
```

## Source Map

| File | Purpose |
| --- | --- |
| `kos_worker/worker.py` | Worker process wiring. |
| `kos_worker/tasks.py` | RQ task entry points. |
| `kos_worker/db.py` | Worker DB/session access. |
| `kos_worker/indexer.py` | Chunk/index coordination. |
| `kos_worker/extractors/pdf.py` | PDF extraction using `pypdf`. |
| `kos_worker/extractors/image.py` | Image metadata/OCR-adjacent extraction helpers. |
| `kos_worker/extractors/web.py` | Safe web content extraction. |
| `kos_worker/extractors/youtube.py` | YouTube transcript extraction. |
| `kos_worker/extractors/csv_ex.py` | CSV text/preview extraction. |
| `kos_worker/extractors/file_.py` | Generic file extraction. |

## Data Flow

```mermaid
sequenceDiagram
  participant API as FastAPI
  participant Redis as Redis/RQ
  participant Worker as kos-worker
  participant DB as Postgres
  participant FS as LIBRARY_ROOT
  participant Q as Qdrant
  API->>DB: create source / ingestion job
  API->>Redis: enqueue kos-ingest job
  Worker->>FS: read uploaded/raw source file or fetched content
  Worker->>DB: update source extracted_text/status
  Worker->>DB: write chunks
  Worker->>Q: upsert vectors when embeddings are enabled
```

## Failure Modes

Redis unavailable means enqueue fails or worker cannot consume jobs. Qdrant unavailable should not make Postgres unusable; vector indexes are rebuildable. Extractor-specific errors should mark source/job error fields rather than deleting source records.

## Modification Entry Points

Add source-type behavior in the relevant extractor and wire it through `tasks.py` or ingestion services. Add regression tests in `tests/worker/test_<extractor>.py`; existing tests cover CSV, PDF, image, web, YouTube, and URL safety.
