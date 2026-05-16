# Frontend API Client

`apps/web/src/lib/api.ts` is the typed boundary between the Next.js app and FastAPI. It centralizes the API base URL, cookie credentials, JSON error normalization, and per-domain helper functions.

## Runtime Behavior

| Concern | Behavior |
| --- | --- |
| Base URL | `process.env.NEXT_PUBLIC_API_URL ?? "http://localhost:8000"` |
| Credentials | Every JSON request sends `credentials: "include"` so browser session cookies are included. |
| Content type | JSON requests set `Content-Type: application/json`; multipart uploads use direct `fetch` without forcing JSON headers. |
| Errors | Non-2xx responses parse `detail` when available and throw `new ApiError(status, message)`. |
| Exports | `apiFetch` exposes the raw generic request helper for hooks/components that need one-off calls. |

## Helper Inventory

| Helper group | Functions |
| --- | --- |
| Auth | `getMe`, `login`, `register`, `logout` |
| Objects | `listObjects`, `listTrashObjects`, `restoreObject`, `updateObject`, `deleteObject`, `archiveObject`, `getObjectBacklinks`, `getObjectRelated` |
| Pages | `createPage`, `getPage`, `updatePage` |
| Assets | `uploadAsset` |
| Sources | `listSources`, `createSource`, `getSource`, `deleteSource` |
| Chats | `listChats`, `getChat`, `importChatContent`, `importChatFile`, `getRawChatUrl`, `generateStructuredChatSummary`, `getStructuredChatSummary`, `applyStructuredChatSummary` |
| Edges | `createEdge`, `listEdges`, `deleteEdge` |
| Search | `keywordSearch`, `vectorSearch`, `hybridSearch` |
| AI | `aiSummarize`, `aiExtractClaims`, `aiExtractTasks`, `aiSuggestLinks`, `aiAnswer`, `aiTriage`, `getInbox`, `aiComplete`, `aiTransform` |
| Workspaces | `listWorkspaces`, `createWorkspace`, `getWorkspace`, `updateWorkspace`, `deleteWorkspace`, `restoreWorkspace` |
| Career memory | `listProjects`, `createProject`, `getProject`, `updateProject`, `deleteProject`, `extractProject`, `generateResumeBullets`, `generateInterviewStory` |
| Career artifacts | `listResumeBulletSets`, `saveResumeBulletSet`, `deleteResumeBulletSet`, `listInterviewStories`, `saveInterviewStory`, `deleteInterviewStory` |

## Request Shapes Worth Preserving

| Surface | Shape |
| --- | --- |
| `importChatContent` | `{content, provider, title?, raw_format?}` to `POST /api/v1/chats/import`. |
| `importChatFile` | Multipart fields `file`, `provider`, optional `title`. |
| `applyStructuredChatSummary` | Posts `structured_summary?`, `create_claims: true`, `create_tasks: true`, `create_concepts: false`, `link_existing_objects: true`. |
| `hybridSearch` | Posts `{q, kind, limit, debug, object_ids}` and returns `HybridSearchResponse`. |
| `aiComplete` | Posts `context_before`, `instruction`, optional `object_id`, and bounded `max_tokens`. |
| `aiTransform` | Posts `text`, transform instruction, optional `object_id`. |

## Coupled Files

| File | Role |
| --- | --- |
| `apps/web/src/types/index.ts` | TypeScript API/domain types imported by `api.ts`. |
| `apps/web/src/lib/hooks/*` | Data hooks that wrap these helpers for pages/components. |
| `apps/web/src/test/msw/handlers.ts` | Mock Service Worker handlers for frontend tests. |
| `apps/web/src/lib/__tests__/api.test.ts` | Client error handling and API helper tests. |

When adding an API endpoint, update the FastAPI schema, `apps/web/src/types/index.ts`, this client file, MSW fixtures/handlers if the UI uses it, and the relevant hook or component.
