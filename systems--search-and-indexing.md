# Search and Indexing

Search combines Postgres-backed keyword search, chunk records, OpenAI embeddings, and Qdrant vector search. Qdrant is derived state; Postgres chunks and objects remain canonical.

## Flow

```mermaid
flowchart LR
  Object[Page/Source/Chat/etc.] --> Text[Plain text]
  Text --> Chunker[search/chunker.py]
  Chunker --> Chunks[(Postgres chunks)]
  Chunks --> Embedding[search/embedding.py]
  Embedding --> Qdrant[(Qdrant)]
  Query[Search query] --> SearchService[search_service.py]
  SearchService --> Keyword[Postgres keyword]
  SearchService --> Qdrant
  Keyword --> Merge[Hybrid merge]
  Qdrant --> Merge
  Merge --> Results[SearchResponse / HybridSearchResponse]
```

## Interfaces

| Interface | File | Notes |
| --- | --- | --- |
| `GET /api/v1/search/keyword` | `api/v1/search.py` | Query params: `q`, optional `kind`, `limit`, `object_ids`. |
| `POST /api/v1/search/vector` | `api/v1/search.py` | `VectorSearchRequest`. |
| `POST /api/v1/search/hybrid` | `api/v1/search.py` | `HybridSearchRequest`; response includes `embeddings_used`. |
| Frontend | `keywordSearch`, `vectorSearch`, `hybridSearch` in `apps/web/src/lib/api.ts` | Used by search UI and project/evidence flows. |
| MCP | `search_objects`, `hybrid_search`, `answer_from_kb` | Read-only tools. |

## Failure Modes

| Failure | Expected behavior |
| --- | --- |
| Missing `OPENAI_API_KEY` | Embedding/AI paths should fail safely; hybrid can report `embeddings_used=false`. |
| Qdrant unavailable | Keyword search and relational data should remain usable; vectors can be rebuilt. |
| Stale chunks | Reindex through `scripts/reindex.py` or service reindex helpers. |
| Empty extracted text | Source/search result may exist without useful snippets. |

## Tests and Fixtures

Search tests live in `tests/api/test_search.py`; frontend search tests live under `apps/web/src/lib/hooks/__tests__/useSearch.test.tsx` and `components/search/__tests__`. Evaluation fixtures live in `tests/fixtures/search_eval_cases.json`.
