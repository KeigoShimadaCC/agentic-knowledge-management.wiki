# Glossary

| Term | Meaning |
| --- | --- |
| `KosObject` | Universal base object row in `objects`; every user-visible knowledge item starts here. |
| Specialization table | A table sharing an object UUID, such as `pages`, `assets`, `sources`, `chats`, or `projects`. |
| `LIBRARY_ROOT` | Local filesystem root for durable files, defaulting to `~/KnowledgeOS/library`. |
| Source | First-class ingested material such as PDF, image, CSV, YouTube, web, or generic file. |
| Asset | Uploaded original file stored by SHA-256 content address. |
| Chunk | Searchable text segment stored in `chunks` and optionally embedded into Qdrant. |
| Edge | Typed relationship in `edges`, such as `links_to`, `cites`, `derives_from`, or `belongs_to_project`. |
| Workspace | Saved multi-pane layout in `workspaces.layout_json`. |
| Agent run | Audit row in `agent_runs` for AI or MCP actions. |
| Object revision | Before/after snapshot in `object_revisions` for auditable object mutations. |
| MCP | Model Context Protocol server `kos-mcp`, used by local agents over stdio. |
| AI-disabled | Expected fallback when `OPENAI_API_KEY` is unset; AI endpoints return controlled errors. |
