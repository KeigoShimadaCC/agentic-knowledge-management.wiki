# MCP Tools

The outbound MCP server lives in `services/mcp/kos_mcp`. `server.py` exits unless `MCP_ENABLED=true`; `config.py` defines 14 read tools and 14 write tools. `tools.py` registers only tools present in `MCP_ALLOWED_TOOLS`, and write tools also require `MCP_ALLOW_WRITE_TOOLS=true`.

## Runtime Contract

| Topic | Behavior | Source |
| --- | --- | --- |
| Entrypoint | `kos-mcp = "kos_mcp.server:run"` | `services/mcp/pyproject.toml` |
| API client | `KosApiClient` calls the FastAPI API at `MCP_API_BASE_URL` | `services/mcp/kos_mcp/client.py` |
| Internal auth | Sends `X-KOS-Internal-Token` when `MCP_INTERNAL_TOKEN` is configured | `client.py`, API MCP auth tests |
| Tool allowlist | `mcp_allowed_tools` defaults to all read and write tool names | `services/mcp/kos_mcp/config.py` |
| Write gate | Write tool names are rejected unless `mcp_allow_write_tools` is true | `tools.py` |
| File access gate | File ingest paths require `MCP_ALLOW_FILE_ACCESS=true` | `tools.py` |
| Redaction | Tool responses pass through recursive redaction before returning to model clients | `services/mcp/kos_mcp/redaction.py` |
| URL safety | `ingest_url` rejects blocked schemes, local hosts, and non-global IPs | `tools.py`, `services/api/app/core/url_safety.py` |

## Read Tools

| Tool | Arguments | Response/side effects |
| --- | --- | --- |
| `search_objects` | `query` required, optional `kind`, `limit` 1-50 | Keyword search over pages, sources, assets, chats; read-only compact object summaries. |
| `hybrid_search` | `query` required, optional `kind`, `limit` 1-50 | Calls hybrid search; falls back to keyword-only behavior when embeddings are unavailable. |
| `get_object` | `object_id` | Generic object metadata: title, kind, tags, timestamps. |
| `get_page` | `page_id`, optional `include_json` | Page title/content/word count; Tiptap JSON only when requested. |
| `get_source` | `source_id`, `include_text`, `max_chars` 100-50000 | Source metadata and truncated extracted text; does not stream raw source files. |
| `get_related_objects` | `object_id`, `depth` 1-2, `limit` 1-50, `direction`, optional `edge_types` | Graph traversal with edge direction and type data. |
| `answer_from_kb` | `question`, optional `kind`, `limit` 1-20 | AI answer with citations and context count; returns an error object if server-side AI is disabled. |
| `get_project` | `project_id` | Career project details. |
| `list_projects` | optional `status`, `skill`, `limit`, `offset` | Paginated/list career memory view. |
| `get_resume_bullet_set` | `bullet_set_id` | Saved resume bullet set. |
| `list_resume_bullet_sets` | `project_id`, optional pagination | Resume bullet sets for a project. |
| `get_interview_story` | `story_id` | Saved STAR story artifact. |
| `list_interview_stories` | `project_id`, optional `question_type`, pagination | Interview stories for a project. |
| `get_project_evidence` | `project_id` | Project-linked evidence objects/edges. |

## Write Tools

| Tool | Arguments | Side effects |
| --- | --- | --- |
| `create_page` | `title`, optional `content_text` | Creates a page object and page row through the API; audited as an agent write. |
| `update_page` | `page_id`, optional title/content fields | Updates page content/version and creates revision history. |
| `create_edge` | `source_id`, `target_id`, `kind`, optional `weight`, `metadata` | Creates a typed graph edge; kind is validated. |
| `archive_object` | `object_id` | Archives/soft-deletes an object rather than hard deleting user data. |
| `ingest_url` | `url`, optional `title`, tags/source metadata | Creates a URL-backed source after URL safety checks. |
| `ingest_file` | file path plus metadata | Requires `MCP_ALLOW_FILE_ACCESS=true`; file path access is explicitly gated. |
| `create_project` | Project fields, tags, confidence | Creates career project memory and base object. |
| `update_project` | `project_id` plus patch fields | Updates project object/specialization fields. |
| `archive_project` | `project_id` | Archives a project. |
| `link_to_project` | project/object IDs and edge metadata | Creates project evidence links. |
| `unlink_from_project` | project/object or edge IDs | Removes project evidence relationship. |
| `extract_project` | `source_id`, options | Runs AI project extraction, optionally creating a project. |
| `generate_and_save_resume_bullets` | project ID plus generation/save options | Generates and persists a `resume_bullet_set`. |
| `generate_and_save_interview_story` | project ID plus generation/save options | Generates and persists an `interview_story`. |

## Untrusted Data Boundaries

MCP clients and model outputs are untrusted. Tool arguments are validated with JSON schemas, URLs are checked before fetch, sensitive response keys are redacted, and write tools are opt-in. The MCP server should be treated as a local automation surface, not a public internet API.

## Testing

| Test file | Coverage |
| --- | --- |
| `services/mcp/tests/test_config.py` | Default allowed tools, read/write grouping, env-driven settings. |
| `services/mcp/tests/test_tools.py` | Tool registration, dispatch, safety gates, response redaction. |
| `services/mcp/tests/test_project_tools.py` | Career/project MCP tools. |
| `tests/api/test_mcp_auth.py` | Internal token auth behavior. |
| `tests/api/test_mcp_writes.py` | API write behavior used by MCP write paths. |

## Modification Entry Points

Add tool names to `READ_TOOLS` or `WRITE_TOOLS` in `config.py`, register a `Tool` and handler branch in `tools.py`, implement the API call in `client.py`, and add MCP tests plus API tests for any write behavior.
