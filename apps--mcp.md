# MCP Server

The MCP server package `kos-mcp` exposes KnowledgeOS to AI clients through a controlled read/write tool surface.

## Run Commands

| Command | Use |
| --- | --- |
| `cd services/mcp && MCP_ENABLED=true uv run kos-mcp` | Run the MCP server. |
| `python scripts/mcp_smoke.py` | Smoke-test MCP/API connectivity. |
| `cd services/mcp && uv run pytest tests -v` | Run MCP package tests. |

## Configuration

| Variable | Default | Notes |
| --- | --- | --- |
| `MCP_ENABLED` | `false` | Server exits unless true. |
| `MCP_API_BASE_URL` | `http://127.0.0.1:8000` | API origin used by MCP tools. |
| `MCP_INTERNAL_TOKEN` | empty | Shared token for internal API auth. |
| `MCP_ALLOWED_TOOLS` | all tools | Tool allowlist. |
| `MCP_ALLOW_WRITE_TOOLS` | `false` | Required for write tool dispatch. |
| `MCP_ALLOW_FILE_ACCESS` | `false` | Required for `ingest_file`. |

## Lifecycle

```mermaid
flowchart LR
  Client[MCP client] --> Server[kos_mcp.server]
  Server --> Tools[kos_mcp.tools]
  Tools --> Redaction[kos_mcp.redaction]
  Tools --> ClientLib[KosApiClient]
  ClientLib --> API[FastAPI /api/v1]
```

The server registers tools dynamically from settings. Every write tool is a privileged automation action and is blocked unless both allowed and write-enabled.

## Modification Entry Points

Use [MCP Tools](api--mcp-tools) as the interface reference. New tools require updates in `config.py`, `tools.py`, `client.py`, and `services/mcp/tests`.
