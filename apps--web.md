# Web App

The web app is a Next.js 14 App Router project in `apps/web`. It uses React 18, Tailwind, Tiptap, SWR, Radix UI primitives, `cmdk`, `sonner`, and `lucide-react`.

## Entry Points

| Item | Path |
| --- | --- |
| Root layout | `apps/web/src/app/layout.tsx` |
| Protected app layout | `apps/web/src/app/(app)/layout.tsx` |
| App shell | `apps/web/src/components/layout/AppShell.tsx` |
| Sidebar | `apps/web/src/components/layout/Sidebar.tsx` |
| API client | `apps/web/src/lib/api.ts` |
| Shared types | `apps/web/src/types/index.ts` |

## Routes

| Route | Purpose |
| --- | --- |
| `/app` | All objects list |
| `/app/pages`, `/app/pages/[id]` | Page list and editor |
| `/app/assets` | Uploaded assets |
| `/app/sources`, `/app/sources/[id]` | Ingested sources and detail previews |
| `/app/chats`, `/app/chats/[id]` | Imported chats and structured summaries |
| `/app/projects`, `/app/projects/[id]` | Career project memory |
| `/app/inbox` | AI triage inbox |
| `/app/trash` | Soft-deleted objects and restore |
| `/login`, `/register`, `/forgot-password` | Auth pages |

## Modification Entry Points

Add API calls in `apps/web/src/lib/api.ts`, hooks in `apps/web/src/lib/hooks`, typed contracts in `apps/web/src/types/index.ts`, and feature UI under `apps/web/src/components/<domain>`.
