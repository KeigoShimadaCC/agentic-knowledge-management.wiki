# MCP Tools

`services/mcp/kos_mcp/config.py` defines 14 read tools and 14 write tools. Write tools are registered only when `MCP_ALLOW_WRITE_TOOLS=true`.

## Read Tools

| Tool | Purpose |
| --- | --- |
| `search_objects` | Keyword search compact object results. |
| `hybrid_search` | Hybrid search with embedding-disabled fallback. |
| `get_object` | Object metadata. |
| `get_page` | Page content, optionally JSON. |
| `get_source` | Source metadata and truncated extracted text. |
| `get_related_objects` | Graph traversal capped by depth. |
| `answer_from_kb` | AI Q&A over KB; returns structured AI-disabled error when needed. |
| `get_project`, `list_projects` | Career project reads. |
| `get_resume_bullet_set`, `list_resume_bullet_sets` | Resume bullet artifact reads. |
| `get_interview_story`, `list_interview_stories` | Interview story reads. |
| `get_project_evidence` | Project evidence listing. |

## Write Tools

`create_page`, `update_page`, `create_edge`, `archive_object`, `ingest_url`, `ingest_file`, `create_project`, `update_project`, `archive_project`, `link_to_project`, `unlink_from_project`, `extract_project`, `generate_and_save_resume_bullets`, and `generate_and_save_interview_story`.

All write tools are rate-limited per agent identity and audited through API writes.
