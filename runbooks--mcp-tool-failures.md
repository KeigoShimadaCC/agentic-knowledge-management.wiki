# MCP Tool Failures Runbook

## Symptom

`kos-mcp` exits, `tools/list` is empty, write tools are missing or rejected, API calls return auth errors, `ingest_file` fails, or the MCP smoke script fails.

## Likely Causes

| Cause | Signal |
| --- | --- |
| `MCP_ENABLED` is false | Server exits with "MCP server is disabled." |
| API base URL is wrong | Tool calls cannot reach FastAPI. |
| Internal token mismatch | API rejects MCP calls that require `X-KOS-Internal-Token`. |
| Write tools disabled | Write calls return a message telling you to set `MCP_ALLOW_WRITE_TOOLS=true`. |
| Tool not allowlisted | Registered tools do not include the expected name. |
| File access disabled | `ingest_file` fails unless `MCP_ALLOW_FILE_ACCESS=true`. |
| URL is unsafe | `ingest_url` rejects blocked schemes/hosts/non-global IPs. |

## Commands to Verify

```bash
cd services/mcp && MCP_ENABLED=true uv run kos-mcp
MCP_ENABLED=true MCP_ALLOW_WRITE_TOOLS=true uv run scripts/mcp_smoke.py
```

The smoke script defaults to:

| Variable | Default |
| --- | --- |
| `MCP_API_BASE_URL` / `KOS_API_BASE_URL` | `http://localhost:8000` |
| `DATABASE_URL` | `postgresql://kos:kospass@localhost:5432/knowledgeos` |
| `MCP_INTERNAL_TOKEN` | `smoke-test-secret` |
| `LIBRARY_ROOT` | `~/KnowledgeOS/library` |

## Source Files to Inspect

| File | Why |
| --- | --- |
| `services/mcp/kos_mcp/config.py` | Read/write tool lists and env settings. |
| `services/mcp/kos_mcp/server.py` | Startup gate for `MCP_ENABLED`. |
| `services/mcp/kos_mcp/tools.py` | Tool schemas, allowlist/write/file gates, URL safety. |
| `services/mcp/kos_mcp/client.py` | API calls and internal token header. |
| `services/mcp/kos_mcp/redaction.py` | Sensitive response redaction. |
| `scripts/mcp_smoke.py` | End-to-end smoke behavior and DB verification. |

## Safe Fix Path

1. Set `MCP_ENABLED=true` and confirm the server starts.
2. Confirm `MCP_API_BASE_URL` points to the running API port.
3. If internal auth is enabled, set matching `MCP_INTERNAL_TOKEN` on API and MCP.
4. For write tools, set both `MCP_ALLOW_WRITE_TOOLS=true` and include the tool in `MCP_ALLOWED_TOOLS`.
5. For file ingest only, set `MCP_ALLOW_FILE_ACCESS=true` and use a file under an expected local path.
6. Run MCP package tests and then `scripts/mcp_smoke.py`.

## Unsafe Actions to Avoid

| Avoid | Reason |
| --- | --- |
| Enabling write tools for untrusted clients | Write tools can create/update/archive user data. |
| Returning raw secret env vars through tools | Redaction is a required trust boundary. |
| Enabling file access broadly | `ingest_file` reads local paths supplied by tool input. |
| Using local/private URLs with `ingest_url` | URL safety intentionally blocks SSRF-prone targets. |

## Related Tests

```bash
cd services/mcp && uv run pytest tests -v
cd tests && PYTHONPATH=../services/api uv run pytest api/test_mcp_auth.py api/test_mcp_writes.py -v
```

Related pages: [MCP Tools](api--mcp-tools), [Security](security), [Known Limitations](reference--known-limitations).
