# Chunks

Chunks are the retrieval unit for search and AI context.

| Field | Semantics |
| --- | --- |
| `object_id` | Object being indexed. |
| `chunk_idx` | Stable position within object. |
| `content` | Plain text segment. |
| `token_count` | Approximate token count. |
| `source_locator` | JSON pointer such as page or object kind context. |
| `content_hash` | Used to skip unchanged chunks. |
| `embedding_status` | `pending`, `running`, `embedded`/`ready`, or `error` depending on flow/docs. |
| `embedding_model` | Model used, normally `text-embedding-3-small`. |
| `qdrant_point_id` | Qdrant point id, normally chunk UUID. |

`chunk_text` creates roughly 1000-character overlapping segments. Reindexing is intended to be repeatable.
