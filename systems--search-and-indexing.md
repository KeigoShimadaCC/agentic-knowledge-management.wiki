# Search and Indexing

Search combines local keyword retrieval, optional OpenAI embeddings, and Qdrant vector lookup.

## Modes

| Mode | Endpoint | Behavior |
| --- | --- | --- |
| Keyword | `GET /api/v1/search/keyword` | Postgres FTS with multilingual `ILIKE` fallback. |
| Vector | `POST /api/v1/search/vector` | Embeds query, searches Qdrant `knowledgeos_chunks`. |
| Hybrid | `POST /api/v1/search/hybrid` | Merges keyword and vector scores; falls back to keyword-only when embeddings are disabled. |

## Index Pipeline

```mermaid
flowchart LR
  Object[Page/source/chat/claim/task/artifact] --> Chunk[chunk_text]
  Chunk --> Table[(chunks)]
  Table --> Embed[EmbeddingProvider]
  Embed --> Qdrant[(knowledgeos_chunks)]
  Qdrant --> Search[Vector/hybrid search]
```

`EmbeddingProvider` implementations include disabled, deterministic mock, and OpenAI providers. Default embedding model is `text-embedding-3-small` with dimension `1536`.

Snippets are structured as plain text plus highlight ranges, not HTML. The frontend renders React `<mark>` nodes and avoids `dangerouslySetInnerHTML`.
