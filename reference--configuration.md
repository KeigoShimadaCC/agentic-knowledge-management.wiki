# Configuration

| Variable | Default / Example | Purpose |
| --- | --- | --- |
| `DATABASE_URL` | `postgresql+asyncpg://kos:kospass@localhost:5432/knowledgeos` | API DB connection; Compose overrides to container host. |
| `REDIS_URL` | `redis://localhost:6379/0` | Queue and MCP rate limit state. |
| `QDRANT_URL` | `http://localhost:6333` | Vector index URL. |
| `LIBRARY_ROOT` | `~/KnowledgeOS/library` | Canonical file storage root. |
| `SESSION_SECRET` | empty | Reserved for future CSRF/signed URLs. |
| `OPENAI_API_KEY` | empty | Enables AI and embedding features. |
| `OPENAI_CHAT_MODEL` | `gpt-4o-mini` | Chat model setting. |
| `OPENAI_MAX_TOKENS` | `2000` | Chat response cap. |
| `EMBEDDING_MODEL` | `text-embedding-3-small` | Embedding model. |
| `EMBEDDING_DIMENSION` | `1536` | Qdrant vector dimension. |
| `QDRANT_COLLECTION` | `knowledgeos_chunks` | Vector collection. |
| `ALLOW_OPEN_REGISTRATION` | `true` | Enables public local registration. |
| `CHAT_IMPORT_MAX_BYTES` | 25 MiB | Max chat import payload. |
| `SEED_DEMO_EXAMPLES` | `false` in env example; Compose sets API true | Demo data startup seeding. |
| `COOKIE_SECURE` | `false` | Set secure cookie flag for HTTPS. |
| `MCP_ENABLED` | `false` | Enables MCP server process. |
| `MCP_API_BASE_URL` | `http://127.0.0.1:8001` in env example | API URL for MCP server. |
| `MCP_INTERNAL_TOKEN` | empty | Shared API/MCP token. |
| `MCP_ALLOW_WRITE_TOOLS` | `false` | Registers write tools when true. |
| `MCP_RATE_LIMIT_PER_MINUTE` | `60` | Write call sliding-window minute cap. |
| `MCP_RATE_LIMIT_PER_HOUR` | `600` | Write call sliding-window hour cap. |
| `NEXT_PUBLIC_UX_SEARCH_V2` | unset | Optional search palette flag. |
| `NEXT_PUBLIC_UX_EDITOR_V2` | unset | Optional editor extensions flag. |
