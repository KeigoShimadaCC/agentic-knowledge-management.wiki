# Debug AI Disabled Runbook

## Symptom

AI endpoints return `503` with `detail="ai_disabled"`, inline editor AI does nothing, summaries are not generated, or expected `agent_runs` are missing.

## Likely Causes

| Cause | Signal |
| --- | --- |
| `OPENAI_API_KEY` is empty | `call_ai` raises `HTTPException(503, "ai_disabled")`. |
| Wrong env file or process | Docker/API service does not see the key you set locally. |
| Model/API failure | `agent_runs.status` becomes `error` with an error message. |
| Malformed structured AI JSON | Career/chat structured services return 502/failed status. |
| No object content | Some endpoints return 422 such as `no_content_to_summarize`. |

## Commands to Verify

```bash
docker compose -f infra/docker-compose.yml ps
docker logs kos-api
curl -sf http://127.0.0.1:8001/api/v1/health
```

For deterministic tests, the repo uses:

```bash
OPENAI_API_KEY=sk-test-stub
```

The test stub returns canned text for AI calls through `services/api/app/ai/client.py`.

## Source Files to Inspect

| File | Why |
| --- | --- |
| `services/api/app/ai/client.py` | `call_ai`, `ai_disabled`, test stub behavior, `agent_runs` writes. |
| `services/api/app/services/ai_service.py` | Summary, extract, suggest, answer, triage behavior. |
| `services/api/app/services/chat_structured_service.py` | Structured chat preview/apply and malformed JSON handling. |
| `services/api/app/services/career_ai_service.py` | Career AI generation and malformed JSON handling. |
| `services/api/app/config.py` | `OPENAI_API_KEY`, model, token settings. |

## Safe Fix Path

1. Confirm the API process sees `OPENAI_API_KEY`.
2. Restart the API process/container after changing env.
3. Reproduce with a small object that has `content_text` or `extracted_text`.
4. Check `agent_runs` for `agent_type`, `status`, `error`, and timestamps.
5. For tests, use `OPENAI_API_KEY=sk-test-stub` instead of a real key.

## Unsafe Actions to Avoid

| Avoid | Reason |
| --- | --- |
| Hardcoding API keys in source or wiki | Secrets must stay out of repo/docs. |
| Treating AI output as verified fact | AI output is untrusted and should be tied to evidence/provenance. |
| Ignoring malformed JSON failures | Structured services intentionally fail rather than silently applying bad data. |

## Related Tests

```bash
cd tests && PYTHONPATH=../services/api uv run pytest api/test_ai.py api/test_inline_ai.py api/test_career_ai.py -v
```

Related pages: [AI Interfaces](api--ai), [AI Workflows](systems--ai-workflows), [Security](security).
