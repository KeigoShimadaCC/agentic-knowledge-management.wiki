# MCP Server

The MCP server is a local stdio server in `services/mcp/kos_mcp`. It exposes read/search tools by default when enabled and write tools only when `MCP_ALLOW_WRITE_TOOLS=true`.

## Run Command

```bash
MCP_ENABLED=true MCP_API_BASE_URL=http://127.0.0.1:8001 MCP_INTERNAL_TOKEN=<same-token-as-api> uv run --project services/mcp kos-mcp
```

## Runtime Flow

```mermaid
flowchart LR
  Agent[MCP client] -->|stdio| MCP[kos-mcp]
  MCP -->|httpx + X-KOS-Internal-Token| API[FastAPI]
  API --> PG[(Postgres)]
  API --> Redis[(Redis rate limit/jobs)]
```

## Key Files

| File | Purpose |
| --- | --- |
| `server.py` | Creates the MCP `Server`, registers tools, exits if disabled. |
| `tools.py` | Tool definitions and handlers. |
| `client.py` | HTTP client for the internal API. |
| `config.py` | `McpSettings`, read/write tool allowlists. |
| `redaction.py` | Strips secret-like keys before returning tool responses. |

Write tools are audited and rate-limited through API endpoints rather than direct database access.
