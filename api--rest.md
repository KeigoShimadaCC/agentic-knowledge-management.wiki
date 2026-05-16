# REST API

All REST routes are mounted by `services/api/app/api/v1/router.py` under `/api/v1`. The API is a cookie-authenticated FastAPI service; browser clients send `credentials: "include"` from `apps/web/src/lib/api.ts`.

## Common Contract

| Topic | Behavior | Source |
| --- | --- | --- |
| Base path | `/api/v1` | `services/api/app/api/v1/router.py` |
| Current user dependency | Most domain routers call `get_current_user` and scope queries by `user.id` | `services/api/app/core/deps.py`, router files |
| Error envelope | FastAPI/Pydantic errors use `detail`; frontend normalizes string/object/list details into `ApiError` | `apps/web/src/lib/api.ts` |
| Pagination | `PaginatedResponse[T]` has `items`, `total`, `page`, `limit`, `pages` | `services/api/app/schemas/common.py` |
| Soft delete | Object-family deletes set `deleted_at` or `is_archived`; restore routes reactivate records | service modules and archive/restore tests |
| Metadata aliases | API JSON uses `metadata`; ORM columns use `metadata_` mapped to `metadata` | `schemas/object.py`, `schemas/edge.py`, `models/object.py`, `models/edge.py` |

## Routers

| Router file | Prefix | Purpose |
| --- | --- | --- |
| `health.py` | `/health` | Container/API health endpoint. |
| `auth.py` | `/auth` | Register, login, logout, and current user. |
| `objects.py` | `/objects` | Generic `KosObject` listing, metadata updates, archive/restore, trash, graph lookup, index status, revision restore. |
| `pages.py` | `/pages` | Page creation and Tiptap/plain-text updates. |
| `assets.py` | `/assets` | Multipart upload, metadata lookup, file download, asset delete. |
| `sources.py` | `/sources` | Source CRUD, restore, extracted text, thumbnails. |
| `edges.py` | `/edges` | Typed graph edge create/list/delete. |
| `search.py` | `/search` | Keyword, vector, and hybrid search. |
| `chats.py` | `/chats` | Chat import, raw storage read, reindex, structured summary preview/apply. |
| `ai.py` | `/ai` | Summaries, extraction, answers, triage, inline editor AI, career AI generation. |
| `projects.py` | `/projects` | Career project memory CRUD. |
| `career_artifacts.py` | `/projects/{project_id}/...`, root artifact IDs | Saved resume bullet sets and interview stories. |
| `workspaces.py` | `/workspaces` | Saved multi-pane layouts. |
| `mcp_connections.py` | `/mcp-connections` | Inbound MCP connection registry. Present in the working tree; the checkout currently has unrelated merge conflicts in config files, so verify branch state before relying on this surface. |

## Endpoint Inventory

| Domain | Methods and paths | Request/response notes |
| --- | --- | --- |
| Health | `GET /health` | Plain service health for Docker healthcheck. |
| Auth | `POST /auth/register`, `POST /auth/login`, `POST /auth/logout`, `GET /auth/me` | `RegisterRequest` requires `EmailStr`, password min length 8, display name 1-100. `AuthResponse` returns `user`; session token itself is an opaque cookie. |
| Objects | `GET /objects`, `POST /objects`, `GET /objects/trash`, `GET /objects/{object_id}`, `PATCH /objects/{object_id}`, `DELETE /objects/{object_id}`, `POST /objects/{object_id}/restore`, `POST /objects/{object_id}/archive` | `ObjectCreate.kind` is validated against `VALID_OBJECT_KINDS`; updates can change title, description, tags, metadata, pinned/archive flags. |
| Object graph | `GET /objects/{object_id}/edges`, `GET /objects/{object_id}/backlinks`, `GET /objects/{object_id}/related` | Returns `EdgeWithObjectsOut` or `RelatedObjectOut`; related traversal accepts `depth` and `limit` in the router. |
| Object index/revisions | `GET /objects/{object_id}/index-status`, `POST /objects/{object_id}/revisions/{rev_id}/restore` | Index status is `not_indexed`, `pending`, `partial`, or `done`. Revision restore uses `ObjectRevision` snapshots. |
| Pages | `POST /pages`, `GET /pages/{page_id}`, `PUT /pages/{page_id}`, `PATCH /pages/{page_id}` | `PageCreate` accepts `title` and `content_json`; `PageUpdate` supports `title`, `content_json`, `content_text`, `expected_version`. |
| Assets | `POST /assets/upload`, `GET /assets/{asset_id}`, `GET /assets/{asset_id}/download`, `DELETE /assets/{asset_id}` | Upload is multipart and bypasses JSON `Content-Type`; response is `{object, asset}`. Files are stored under `LIBRARY_ROOT`. |
| Sources | `POST /sources`, `GET /sources`, `GET /sources/{source_id}`, `PATCH /sources/{source_id}`, `DELETE /sources/{source_id}`, `POST /sources/{source_id}/restore`, `GET /sources/{source_id}/text`, `GET /sources/{source_id}/thumbnail` | `SourceCreate` requires `asset_id` for file-backed types and a safe HTTP(S) `url` for web/youtube. |
| Edges | `POST /edges`, `GET /edges`, `DELETE /edges/{edge_id}` | `EdgeCreate.kind` is validated against canonical and legacy edge kinds. Uniqueness is enforced on source, target, kind. |
| Search | `GET /search/keyword`, `POST /search/vector`, `POST /search/hybrid` | Keyword accepts query params; vector/hybrid use JSON request bodies. Hybrid response includes per-result keyword/vector scores and `embeddings_used`. |
| Chats | `POST /chats/import`, `GET /chats`, `GET /chats/{chat_id}`, `GET /chats/{chat_id}/raw`, `DELETE /chats/{chat_id}`, `POST /chats/{chat_id}/restore`, `POST /chats/{chat_id}/reindex` | Import supports JSON content and multipart file upload. Raw import payloads are stored outside Postgres under `LIBRARY_ROOT`. |
| Structured chat | `POST /chats/{chat_id}/structured-summary`, `GET /chats/{chat_id}/structured-summary`, `POST /chats/{chat_id}/structured-summary/apply` | Preview stores a structured summary and `agent_run_id`; apply can create claim/task objects and edges. |
| AI object tools | `POST /ai/summarize`, `POST /ai/extract-claims`, `POST /ai/extract-tasks`, `POST /ai/suggest-links`, `POST /ai/answer`, `POST /ai/triage`, `GET /ai/inbox` | Uses `services/api/app/services/ai_service.py` and `services/api/app/ai/client.py`; AI-disabled paths return errors rather than fabricating results. |
| Inline editor AI | `POST /ai/complete`, `POST /ai/transform` | `AiCompleteRequest` accepts `context_before`, optional `context_after`, instruction `continue`/`expand`, optional `object_id`, and bounded `max_tokens`; transform supports `improve`, `concise`, `grammar`, `summarize`. |
| Career AI | `POST /ai/extract-project`, `POST /ai/generate-resume-bullets`, `POST /ai/generate-interview-story` | Project extraction can create a `project`; generated bullets/stories return evidence IDs and an `agent_run_id`. |
| Projects | `POST /projects`, `GET /projects`, `GET /projects/{project_id}`, `PATCH /projects/{project_id}`, `DELETE /projects/{project_id}` | Project skills are normalized to lowercase unique values; metrics must contain primitive values. |
| Career artifacts | `POST/GET /projects/{project_id}/resume-bullet-sets`, `GET/DELETE /resume-bullet-sets/{bullet_set_id}`, `POST/GET /projects/{project_id}/interview-stories`, `GET/DELETE /interview-stories/{story_id}` | Saved artifacts are also `objects` of kind `resume_bullet_set` or `interview_story`. |
| Workspaces | `POST /workspaces`, `GET /workspaces`, `GET /workspaces/{workspace_id}`, `PATCH /workspaces/{workspace_id}`, `DELETE /workspaces/{workspace_id}`, `POST /workspaces/{workspace_id}/restore` | Layout validation requires unique pane IDs, an active pane reference, 1-4 panes, and approximate 100% sizing. |
| MCP connections | `GET /mcp-connections/`, `POST /mcp-connections/`, `GET /mcp-connections/{connection_id}`, `PATCH /mcp-connections/{connection_id}`, `DELETE /mcp-connections/{connection_id}`, `POST /mcp-connections/{connection_id}/test` | Planned/active branch surface for stdio/SSE connection records. Requires encryption config for secret env vars. |

## Example Calls

```bash
curl -s http://127.0.0.1:8001/api/v1/health
```

```bash
curl -s -X POST http://127.0.0.1:8001/api/v1/pages \
  -H 'Content-Type: application/json' \
  --cookie 'kos_session=...' \
  -d '{"title":"Research note","content_json":{"type":"doc","content":[]}}'
```

```bash
curl -s -X POST http://127.0.0.1:8001/api/v1/search/hybrid \
  -H 'Content-Type: application/json' \
  --cookie 'kos_session=...' \
  -d '{"q":"postgres indexing","kind":"page","limit":10,"debug":false}'
```

## Modification Entry Points

| Change | Start here |
| --- | --- |
| Add a route | Add router function in `services/api/app/api/v1/<domain>.py`, include it from `router.py` if new domain. |
| Add request/response fields | Update `services/api/app/schemas/<domain>.py`, model/service mapping, frontend type in `apps/web/src/types/index.ts`, and client helper in `apps/web/src/lib/api.ts`. |
| Add persistence | Add SQLAlchemy model/change plus Alembic migration under `services/api/alembic/versions`. |
| Change business rules | Prefer `services/api/app/services/*_service.py`; keep routers thin. |
| Add API tests | Add `tests/api/test_<domain>.py`; most tests use real FastAPI plus Postgres fixtures. |
