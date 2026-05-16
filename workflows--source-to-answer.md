# Source to Answer Workflow

## Goal

Import source material, extract/index it, and answer a user question with citations from the knowledge base.

## Entry Points

| Surface | Entry point |
| --- | --- |
| UI | Sources/assets views under `apps/web/src/app/(app)/app/sources` and `app/assets`. |
| Frontend API | `uploadAsset`, `createSource`, `hybridSearch`, `aiAnswer` in `apps/web/src/lib/api.ts`. |
| REST | `POST /api/v1/assets/upload`, `POST /api/v1/sources`, `POST /api/v1/search/hybrid`, `POST /api/v1/ai/answer`. |
| MCP | `ingest_url`, `ingest_file`, `hybrid_search`, `answer_from_kb`. |

## Data Flow

```mermaid
sequenceDiagram
  participant UI as Web UI
  participant API as FastAPI
  participant DB as Postgres
  participant FS as LIBRARY_ROOT
  participant RQ as Redis/RQ
  participant W as Worker
  participant Q as Qdrant
  participant AI as OpenAI

  UI->>API: upload asset or create URL source
  API->>FS: store uploaded file when file-backed
  API->>DB: create objects/source/ingestion_jobs
  API->>RQ: enqueue source_ingestion
  W->>FS: read file or fetched source content
  W->>DB: write extracted_text/status
  W->>RQ: enqueue reindex_object
  W->>DB: write chunks
  W->>Q: upsert vectors
  UI->>API: ask question
  API->>DB: keyword/chunk lookup
  API->>Q: vector lookup
  API->>AI: answer from context
  API->>DB: write agent_runs
  API-->>UI: answer + citations
```

## Persisted State

| State | Location |
| --- | --- |
| Uploaded file | `LIBRARY_ROOT`, `assets.storage_path` |
| Source metadata/extraction | `objects`, `sources`, `ingestion_jobs` |
| Search chunks | `chunks` |
| Vector points | Qdrant collection, rebuildable |
| AI answer audit | `agent_runs` |

## Trust Boundaries

Uploaded files, fetched web pages, YouTube transcripts, extracted text, and AI answers are untrusted. URL-backed sources must pass URL safety before fetch. AI answers should be evaluated through citations.

## Related Tests

```bash
cd tests && PYTHONPATH=../services/api uv run pytest api/test_assets.py api/test_sources.py api/test_search.py api/test_ai.py -v
cd tests && PYTHONPATH=../services/api:../services/worker uv run pytest worker/ -v
pnpm test:e2e
```

## Modification Entry Points

Change API creation in `services/api/app/api/v1/sources.py`, source services in `services/api/app/services/source_service.py`, extraction in `services/worker/kos_worker/extractors`, search in `services/api/app/services/search_service.py`, and answer behavior in `services/api/app/services/ai_service.py`.
