# Frontend UX

The frontend uses a domain-component structure and a small local design system.

## UI Foundation

| Area | Path |
| --- | --- |
| Tokens | `apps/web/src/styles/tokens.css`, `tailwind.config.ts` |
| Primitives | `apps/web/src/components/ui` |
| Layout | `components/layout/AppShell.tsx`, `Sidebar.tsx`, `ListShell.tsx` |
| Search | `components/search/SearchModal.tsx`, `SearchCommand.tsx` |
| Editor | `components/editor/PageEditor.tsx`, `EditorToolbar.tsx`, Tiptap extensions |
| Workspaces | `components/workspace` |
| Career UI | `components/projects` |

Feature flags in `.env.example` include `NEXT_PUBLIC_UX_SEARCH_V2` and `NEXT_PUBLIC_UX_EDITOR_V2`, both defaulting off when unset.

Accessibility docs live in `docs/A11Y.md`; shortcut registry lives in `apps/web/src/lib/shortcuts/registry.ts`.
