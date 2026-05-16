# Frontend Client

`apps/web/src/lib/api.ts` is the browser-side client wrapper. It centralizes base URL handling, JSON parsing, error formatting, credentials, and typed helper functions.

## Function Groups

| Group | Examples |
| --- | --- |
| Auth | `getMe`, `login`, `register`, `logout` |
| Objects/pages/assets | `listObjects`, `createPage`, `getPage`, `updatePage`, `uploadAsset` |
| Sources/chats | `listSources`, `createSource`, `getSource`, `importChatContent`, `importChatFile` |
| Graph/search | `createEdge`, `listEdges`, `keywordSearch`, `vectorSearch`, `hybridSearch`, `getObjectBacklinks` |
| AI | `aiSummarize`, `aiExtractClaims`, `aiAnswer`, `aiTriage` |
| Workspaces | `listWorkspaces`, `createWorkspace`, `updateWorkspace`, `restoreWorkspace` |
| Projects/career | `listProjects`, `extractProject`, `generateResumeBullets`, `saveResumeBulletSet` |

Hooks in `apps/web/src/lib/hooks` wrap SWR behavior around these functions.
