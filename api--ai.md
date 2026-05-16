# AI Interfaces

AI interfaces are intentionally explicit. User data is sent to OpenAI only when a user or agent invokes an AI-backed endpoint.

| Schema File | Purpose |
| --- | --- |
| `schemas/ai.py` | Summarize, extract, suggestions, answer, triage. |
| `schemas/project.py` | Project extraction request and draft response. |
| `schemas/career_ai.py` | Resume bullet and STAR story generation. |
| `schemas/chat.py` | Structured chat summary preview/apply shapes. |

## Prompt and Client Code

| File | Purpose |
| --- | --- |
| `app/ai/client.py` | `call_ai()` wrapper and test stub behavior. |
| `app/ai/prompts.py` | General AI workflow prompt templates. |
| `services/career_ai_prompts.py` | Career prompt templates with prompt versions. |
| `services/chat_structured_service.py` | Strict JSON parsing, repair, preview/apply. |

When `OPENAI_API_KEY=sk-test-stub`, E2E summary tests return a canned summary without network calls.
