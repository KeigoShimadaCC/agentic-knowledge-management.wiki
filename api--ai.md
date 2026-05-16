# AI Interfaces

AI features are exposed through REST endpoints, frontend helpers, and MCP tools. They are grounded in object IDs and usually write `agent_runs` for provenance.

## API Endpoints

| Endpoint | Request schema | Response schema | Purpose |
| --- | --- | --- | --- |
| `POST /api/v1/ai/summarize` | `SummarizeRequest(object_id, force=false)` | `SummarizeResponse(summary, agent_run_id, cached)` | Summarize an object. |
| `POST /api/v1/ai/extract-claims` | `ExtractRequest(object_id)` | `ExtractResponse(items, agent_run_id)` | Extract claim objects from content. |
| `POST /api/v1/ai/extract-tasks` | `ExtractRequest(object_id)` | `ExtractResponse(items, agent_run_id)` | Extract task objects from content. |
| `POST /api/v1/ai/suggest-links` | `SuggestLinksRequest(object_id, limit=5)` | `SuggestLinksResponse(suggestions, agent_run_id)` | Suggest graph links to existing objects. |
| `POST /api/v1/ai/answer` | `AnswerRequest(q, kind?, limit=10, object_ids?)` | `AnswerResponse(answer, citations, agent_run_id, context_count)` | Answer from the knowledge base with citations. |
| `POST /api/v1/ai/triage` | `TriageRequest(object_id)` | `TriageResponse(suggested_tags, suggested_title?, summary, agent_run_id)` | Suggest inbox tags/title/summary. |
| `GET /api/v1/ai/inbox` | `limit`, `offset` | `PaginatedResponse[ObjectOut]` | Inbox view for triage candidates. |
| `POST /api/v1/ai/extract-project` | `ExtractProjectRequest(source_id, create=true, period_hint?)` | `ExtractProjectResponse(draft, project_id?, agent_run_id, source_id)` | Extract career project memory from a source. |
| `POST /api/v1/ai/generate-resume-bullets` | `GenerateResumeBulletsRequest` | `GenerateResumeBulletsResponse` | Generate evidence-backed resume bullets. |
| `POST /api/v1/ai/generate-interview-story` | `GenerateInterviewStoryRequest` | `GenerateInterviewStoryResponse` | Generate STAR interview story. |
| `POST /api/v1/ai/complete` | `AiCompleteRequest` | `AiCompleteResponse` | Inline editor continuation/expansion. |
| `POST /api/v1/ai/transform` | `AiTransformRequest` | `AiTransformResponse` | Inline editor text transform. |

## Prompt and Client Surfaces

| File | Role |
| --- | --- |
| `services/api/app/ai/client.py` | OpenAI client wrapper and disabled-AI behavior. |
| `services/api/app/ai/prompts.py` | General prompt text. |
| `services/api/app/services/ai_service.py` | Object-level summaries, extraction, link suggestions, answers, triage. |
| `services/api/app/services/career_ai_service.py` | Career project extraction and generation orchestration. |
| `services/api/app/services/career_ai_prompts.py` | Career-specific prompt templates. |
| `services/api/app/services/chat_structured_service.py` | Structured chat summary preview/apply. |
| `services/api/app/services/agent_run_service.py` | Agent run lifecycle/audit records. |

## Bounded Inputs

| Schema | Important bounds |
| --- | --- |
| `SuggestLinksRequest.limit` | 1-20 |
| `AnswerRequest.limit` | 1-50 |
| `GenerateResumeBulletsRequest.count` | 1-5 |
| `GenerateResumeBulletsRequest.max_evidence_objects` | 1-20 |
| `GenerateInterviewStoryRequest.max_words` | 100-800 |
| `GenerateInterviewStoryRequest.max_evidence_objects` | 1-20 |
| `AiCompleteRequest.context_before` | 1-4000 chars |
| `AiCompleteRequest.context_after` | max 1000 chars |
| `AiCompleteRequest.max_tokens` | 50-500 |
| `AiTransformRequest.text` | 1-8000 chars |

## Untrusted Output

AI-generated text is untrusted. The system records `agent_run_id`, keeps evidence IDs where relevant, and validates structured outputs with Pydantic schemas before applying them. Generated career artifacts are persisted as object specializations only after explicit save/apply flows.

## Frontend and MCP Entrypoints

Frontend helpers live in `apps/web/src/lib/api.ts`: `aiSummarize`, `aiExtractClaims`, `aiExtractTasks`, `aiSuggestLinks`, `aiAnswer`, `aiTriage`, `aiComplete`, `aiTransform`, `extractProject`, `generateResumeBullets`, `generateInterviewStory`. MCP exposes `answer_from_kb`, `extract_project`, `generate_and_save_resume_bullets`, and `generate_and_save_interview_story`.
