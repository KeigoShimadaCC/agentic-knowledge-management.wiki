# Background

The north star is a local-first personal AI knowledge base. The user can dump notes, files, web sources, chats, and project evidence into one system, then structure, search, link, and reason over that information without a cloud dependency.

The project is built in phases. Completed areas include foundation, sources, search, graph lite, AI assistant, chat import, MCP read/write tools, workspace layouts, career memory, testing infrastructure, UX polish, and stabilization. `PROGRESS.md` marks Phase 11A interactive tutorial as in progress, while Phase 11B/11C and Phase 12 are currently phase plans/future context in the committed main branch.

The design intentionally keeps canonical data local: Postgres for structured state and the local library for large files. AI providers are optional accelerators, not required for core CRUD and keyword search.
