# API

KnowledgeOS exposes three primary interface surfaces: REST API, MCP tools, and the frontend API client.

| Interface | Consumer | Source |
| --- | --- | --- |
| REST API | Web app, local scripts, MCP server | `services/api/app/api/v1` |
| MCP tools | Claude, Codex, Cursor, local agents | `services/mcp/kos_mcp/tools.py` |
| Frontend client | React components and hooks | `apps/web/src/lib/api.ts` |

## Cross-Cutting Contract

- Authenticated REST requests use the `kos_session` cookie.
- MCP calls use `X-KOS-Internal-Token` and fall through to cookie auth only when token auth is absent or invalid.
- Errors use FastAPI `detail` payloads; common paginated responses use `PaginatedResponse`.
- External content and user-provided content are untrusted.
- AI endpoints require `OPENAI_API_KEY` and degrade with controlled 503 responses.
