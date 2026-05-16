# Chunks

Chunks are the search and RAG indexing unit. They live in Postgres and can be mirrored into Qdrant for vector search.

## Persistence

| Field | Meaning |
| --- | --- |
| `id` | UUID primary key. |
| `user_id` | Owner. |
| `object_id` | Source object. |
| `chunk_idx` | Per-object chunk order; unique with `object_id`. |
| `content` | Plain text chunk content. |
| `token_count` | Optional approximate token count. |
| `metadata_` | JSONB metadata column. |
| `source_locator` | Optional JSON locator for source position. |
| `content_hash` | Used to detect content changes. |
| `embedding_status` | `pending` by default; used by index status logic. |
| `embedding_model` | Embedding model name when embedded. |
| `embedded_at` | Timestamp when vector was created. |
| `qdrant_point_id` | Qdrant vector point ID. |

## Related Code

| File | Role |
| --- | --- |
| `services/api/app/search/chunker.py` | Chunk splitting. |
| `services/api/app/services/chunk_service.py` | Chunk persistence/status helpers. |
| `services/api/app/search/embedding.py` | Embedding generation. |
| `services/api/app/search/qdrant_client.py` | Qdrant collection and point operations. |
| `services/api/app/services/search_service.py` | Keyword/vector/hybrid search orchestration. |
| `services/worker/kos_worker/indexer.py` | Worker-side indexing. |
