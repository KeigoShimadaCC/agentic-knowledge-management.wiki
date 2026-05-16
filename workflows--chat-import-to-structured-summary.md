# Chat Import to Structured Summary Workflow

## Goal

Import a chat transcript, generate a structured summary preview, and apply selected extracted claims/tasks/edges into the knowledge graph.

## Entry Points

| Surface | Entry point |
| --- | --- |
| UI | `/app/chats` and chat detail routes. |
| Frontend API | `importChatContent`, `importChatFile`, `generateStructuredChatSummary`, `getStructuredChatSummary`, `applyStructuredChatSummary`. |
| REST | `POST /api/v1/chats/import`, `POST/GET /api/v1/chats/{chat_id}/structured-summary`, `POST /api/v1/chats/{chat_id}/structured-summary/apply`. |

## Data Flow

```mermaid
sequenceDiagram
  participant UI as Web UI
  participant API as FastAPI
  participant FS as LIBRARY_ROOT
  participant DB as Postgres
  participant AI as OpenAI
  participant RQ as Redis/RQ

  UI->>API: import chat JSON/MD/TXT
  API->>FS: store raw chat payload
  API->>DB: create objects + chats
  API->>RQ: enqueue reindex chat
  UI->>API: generate structured summary
  API->>AI: request strict JSON summary
  API->>DB: save structured_summary preview + agent_run + revision
  UI->>API: apply summary
  API->>DB: create/reuse claim/task objects
  API->>DB: create derives_from/created_from edges
  API->>RQ: reindex created objects/chat
```

## Persisted State

| State | Location |
| --- | --- |
| Raw chat file | `chats.raw_storage_path` under `LIBRARY_ROOT` |
| Parsed turns/text | `chats.parsed_turns`, `chats.content_text` |
| Preview | `chats.structured_summary`, status `previewed`, hash, agent run ID |
| Applied objects | `objects.kind="claim"` and `objects.kind="task"` |
| Applied graph | `edges.kind="derives_from"` or `created_from` |
| Audit | `agent_runs`, `object_revisions` |

## Trust Boundaries

Imported chat content is user-provided untrusted data. Structured summary output is AI-generated and schema-validated. Apply creates durable objects only through an explicit apply endpoint.

## Related Tests

```bash
cd tests && PYTHONPATH=../services/api uv run pytest api/test_chats.py unit/test_chat_parser.py unit/test_chat_structured_service.py -v
pnpm test:web
```

## Modification Entry Points

Change import parsing in `services/api/app/services/chat_service.py` and `chat_parser.py`. Change structured summary prompts/apply behavior in `services/api/app/services/chat_structured_service.py`. Update frontend helpers in `apps/web/src/lib/api.ts` and chat components/routes.
