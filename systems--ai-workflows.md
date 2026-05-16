# AI Workflows

AI features are opt-in through `OPENAI_API_KEY`. If the key is missing, AI endpoints return controlled 503 errors and do not write partial state.

## API Surface

| Endpoint | Agent Type / Purpose |
| --- | --- |
| `POST /api/v1/ai/summarize` | Summarize page/source and cache in object metadata. |
| `POST /api/v1/ai/extract-claims` | Create `claim` objects and graph edges. |
| `POST /api/v1/ai/extract-tasks` | Create `task` objects and graph edges. |
| `POST /api/v1/ai/suggest-links` | Read-only link suggestions. |
| `POST /api/v1/ai/answer` | KB Q&A using hybrid search and citations. |
| `POST /api/v1/ai/triage` | Read-only title/tag/summary suggestions. |
| `GET /api/v1/ai/inbox` | Untagged/recent objects for triage. |
| `POST /api/v1/ai/extract-project` | Draft or persist a career project. |
| `POST /api/v1/ai/generate-resume-bullets` | Evidence-linked resume bullets. |
| `POST /api/v1/ai/generate-interview-story` | STAR interview story. |

`app/ai/client.py` wraps OpenAI calls and creates `agent_runs` records. Tests use mock OpenAI clients and `OPENAI_API_KEY=sk-test-stub` for deterministic E2E summary behavior.
