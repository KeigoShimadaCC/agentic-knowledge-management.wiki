# Configuration

Configuration is split between the FastAPI service, MCP server, Docker Compose, and frontend environment. Python settings use `pydantic-settings` with `.env` support.

## API Settings

`services/api/app/config.py` defines `Settings`. The current checkout contains unrelated merge-conflict markers in this file, so treat conflict-only values as branch-local until resolved.

| Setting | Default | Meaning |
| --- | --- | --- |
| `DATABASE_URL` | `postgresql+asyncpg://kos:kospass@localhost:5432/knowledgeos` | Async SQLAlchemy/Postgres connection. Docker overrides this to the `postgres` service. |
| `REDIS_URL` | `redis://localhost:6379/0` | RQ queue/backend connection. |
| `QDRANT_URL` | `http://localhost:6333` | Vector index service. |
| `LIBRARY_ROOT` | `~/KnowledgeOS/library` | Local file root for uploads, raw chats, extracted files, thumbnails, backups. Docker sets `/library`. |
| `SESSION_SECRET` | empty | Reserved for future signed flows; current session cookies are opaque tokens stored as hashes in Postgres. |
| `DEBUG` | `false` | Enables debug behavior in service code. |
| `OPENAI_API_KEY` | empty | Enables AI calls; empty means AI paths should fail safely or return disabled errors. |
| `OPENAI_CHAT_MODEL` | `gpt-4o-mini` | Chat model used by AI services. |
| `OPENAI_MAX_TOKENS` | `2000` | Server-side max token setting for AI outputs. |
| `EMBEDDING_MODEL` | `text-embedding-3-small` | Embedding model for vector indexing. |
| `EMBEDDING_DIMENSION` | `1536` | Qdrant vector dimension. |
| `QDRANT_COLLECTION` | `knowledgeos_chunks` | Vector collection name. |
| `ALLOW_OPEN_REGISTRATION` | `true` | When false, `POST /auth/register` returns 403 for closed appliance mode. |
| `CHAT_IMPORT_MAX_BYTES` | `25 * 1024 * 1024` | Maximum chat import payload size. |
| `SEED_DEMO_EXAMPLES` | `false` | Seeds demo pages/source/chat/edges on API startup when true. |
| `DEMO_SEED_EMAIL` | `demo@example.com` | Demo account email. |
| `DEMO_SEED_PASSWORD` | `demo-demo-demo` | Demo account password. |
| `DEMO_SEED_DISPLAY_NAME` | `Demo` | Demo display name. |
| `COOKIE_SECURE` | `false` | Enables Secure flag on `kos_session`; set true behind HTTPS. |
| `MCP_INTERNAL_TOKEN` | empty | Shared internal token for MCP/API calls via `X-KOS-Internal-Token`; empty disables that protection. |
| `MCP_RATE_LIMIT_PER_MINUTE` | `60` | Write limit per agent identity. |
| `MCP_RATE_LIMIT_PER_HOUR` | `600` | Hourly write limit per agent identity. |
| `MCP_AGENT_ID_HEADER` | `X-KOS-Agent-Id` | Header used to identify MCP agents for rate limiting. |
| `AI_AUTO_PROCESS` | conflict-side value | Planned/branch-local background AI auto-processing flag. Resolve `config.py` before documenting as stable. |
| `AI_AUTO_PROCESS_TASKS` | conflict-side value | Planned/branch-local task list: `summarize`, `extract_claims`, `suggest_links`. |
| `MCP_ENV_ENCRYPTION_KEY` | conflict-side value | Planned/branch-local Fernet key for MCP connection env var encryption. |

## MCP Settings

`services/mcp/kos_mcp/config.py` defines a separate `McpSettings`.

| Setting | Default | Meaning |
| --- | --- | --- |
| `MCP_ENABLED` | `false` | Server exits unless true. |
| `MCP_API_BASE_URL` | `http://127.0.0.1:8000` | FastAPI base URL used by MCP tools. |
| `MCP_INTERNAL_TOKEN` | empty | Token sent to API if configured. |
| `MCP_ALLOWED_TOOLS` | all read + write tool names | Allowlist for registered tools. |
| `MCP_ALLOW_WRITE_TOOLS` | `false` | Additional gate for write tools. |
| `MCP_ALLOW_FILE_ACCESS` | `false` | Additional gate for file ingest. |

## Frontend Settings

| Setting | Default/Compose value | Meaning |
| --- | --- | --- |
| `NEXT_PUBLIC_API_URL` | fallback `http://localhost:8000`; Docker sets `http://localhost:8001` | Browser-visible API origin. |
| `API_URL` | Docker sets `http://api:8000` | Internal container API URL for server-side code if needed. |

## Docker Compose Defaults

| Service | Host binding | Notes |
| --- | --- | --- |
| `postgres` | `127.0.0.1:5433 -> 5432` | DB name/user/password default to `knowledgeos`/`kos`/`kospass`. |
| `redis` | `127.0.0.1:6379 -> 6379` | RQ queue backend. |
| `qdrant` | `127.0.0.1:6333`, `127.0.0.1:6334` | Vector search storage. |
| `api` | `127.0.0.1:8001 -> 8000` | Runs Alembic upgrade then Uvicorn reload. |
| `web` | `127.0.0.1:3000 -> 3000` | Next.js dev server. |
| `worker` | no host port | Runs `.venv/bin/rq worker kos-ingest --url $REDIS_URL`. |

## Env File Sources

| File | Purpose |
| --- | --- |
| `infra/.env.example` | Compose seed/reference values. |
| `infra/.env` | Created by `bash scripts/setup.sh`; local-only. |
| `services/api/.env` | Read by API `Settings` when running service-local commands. |
| `services/mcp/.env` | Read by MCP `McpSettings` when running `kos-mcp`. |
