# REST API

All REST endpoints are mounted under `/api/v1`.

| Domain | Main Endpoints |
| --- | --- |
| Health | `GET /health` |
| Auth | `POST /auth/register`, `POST /auth/login`, `POST /auth/logout`, `GET /auth/me` |
| Objects | `GET/POST /objects`, `GET/PATCH/DELETE /objects/{id}`, `/trash`, `/restore`, `/archive`, `/index-status` |
| Pages | `POST /pages`, `GET/PUT/PATCH /pages/{id}` |
| Assets | `POST /assets/upload`, `GET /assets/{id}`, `GET /assets/{id}/download`, `DELETE /assets/{id}` |
| Sources | `POST/GET /sources`, `GET/PATCH/DELETE /sources/{id}`, `/restore`, `/text`, `/thumbnail` |
| Edges | `POST/GET /edges`, `DELETE /edges/{id}`, object edge/backlink/related endpoints |
| Search | `GET /search/keyword`, `POST /search/vector`, `POST /search/hybrid` |
| Chats | `POST /chats/import`, `GET /chats`, chat detail/raw/delete/restore/reindex/structured-summary endpoints |
| AI | summarize, extract, suggest, answer, triage, project extraction, career generation |
| Projects | `POST/GET /projects`, `GET/PATCH/DELETE /projects/{project_id}` |
| Career artifacts | project resume bullet sets and interview stories endpoints |
| Workspaces | `POST/GET /workspaces`, `GET/PATCH/DELETE /workspaces/{id}`, restore |

Use `docs/API.md` in the repo for full example payloads.
