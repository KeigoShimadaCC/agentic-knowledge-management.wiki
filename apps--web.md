# Web App

The web app is a Next.js application in `apps/web`. It is the primary human interface for pages, sources, assets, search, chats, projects, workspaces, graph panels, and inline AI.

## Run Commands

| Command | Use |
| --- | --- |
| `pnpm dev` | Runs all workspace dev servers in parallel. |
| `pnpm -F @kos/web dev` | Runs only the web app when package filters are available. |
| `docker compose -f infra/docker-compose.yml up -d web` | Runs the Docker web service after dependencies are healthy. |
| `pnpm lint` | Lints frontend packages. |
| `pnpm typecheck` | TypeScript checks frontend packages. |
| `pnpm test:web` | Runs Vitest web tests. |

## Lifecycle

The browser calls `NEXT_PUBLIC_API_URL` through helpers in `apps/web/src/lib/api.ts`. Docker sets that URL to `http://localhost:8001` because the API container maps host port 8001 to container port 8000. In local non-Docker development, the client falls back to `http://localhost:8000`.

```mermaid
flowchart LR
  Browser --> Next[Next.js app]
  Next --> ApiClient[apps/web/src/lib/api.ts]
  ApiClient --> API[FastAPI /api/v1]
  API --> Postgres[(Postgres)]
  API --> Library[LIBRARY_ROOT]
```

## Source Map

| Area | Files |
| --- | --- |
| Routes | `apps/web/src/app/(app)/app/**/page.tsx`, auth routes under `apps/web/src/app/(auth)` |
| Layout | `components/layout/AppShell.tsx`, `Sidebar.tsx`, `MobileNav.tsx`, `ListShell.tsx` |
| UI primitives | `components/ui/*`, `styles/tokens.css`, `tailwind.config.ts` |
| API helpers | `lib/api.ts` |
| Hooks | `lib/hooks/usePage.ts`, `useSources.ts`, `useSearch.ts`, `useAuth.ts`, `useProjects.ts`, `useChats.ts`, `useAssets.ts` |
| Editor | `components/editor/PageEditor.tsx`, `EditorToolbar.tsx`, Tiptap extensions |
| Search | `components/search/SearchModal.tsx`, `SearchCommand.tsx`, `SearchFilters.tsx` |
| Workspaces | `components/workspace/*`, `hooks/useCrossPane.ts` |
| Career memory | `components/projects/*`, routes under `/app/projects` |
| Tests/mocks | `vitest.config.ts`, `vitest.setup.ts`, `src/test/msw`, component `__tests__` |

## Modification Entry Points

Add route-level screens under `apps/web/src/app/(app)/app`. Shared behavior should go into hooks under `apps/web/src/lib/hooks` and typed API helpers in `apps/web/src/lib/api.ts`. For backend-coupled changes, update `apps/web/src/types/index.ts` and MSW handlers before changing components.
