# Design Decisions

| Decision | Rationale |
| --- | --- |
| Local-first Docker Compose | Keeps personal data on the user's Mac and makes setup reproducible. |
| Universal `KosObject` base | Lets pages, assets, sources, chats, projects, and artifacts share search, graph, tags, and lifecycle behavior. |
| Postgres plus filesystem are canonical | Structured data and large binaries need different storage; indexes can be rebuilt. |
| Soft deletes | Prevents accidental data loss and supports restore/trash workflows. |
| Audited agent writes | AI and MCP actions need traceability and rollback context. |
| MCP over internal API | Agents use the same validated boundary as the app instead of direct DB/filesystem mutation. |
| Qdrant as derived index | Semantic search is valuable but should not become operational truth. |
| Explicit AI actions | User data should leave the machine only when an AI feature is invoked. |
| Phase docs | Large changes are decomposed into inspectable, testable implementation contracts. |
