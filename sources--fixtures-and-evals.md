# Fixtures and Evals

| Path | Purpose |
| --- | --- |
| `tests/fixtures/search_eval_cases.json` | Search quality cases, including multilingual keyword behavior. |
| `tests/fixtures/chats/chatgpt_sample.json` | ChatGPT import parser fixture. |
| `tests/fixtures/chats/claude_sample.md` | Claude-like Markdown parser fixture. |
| `tests/fixtures/chats/plain_transcript.txt` | Plain text chat fallback fixture. |
| `apps/web/src/test/msw` | Web test API fixtures and handlers. |
| `tests/e2e/fixtures` | Playwright API/user/page helpers. |

Search eval cases document expected object kinds and modes. Keyword cases must work without `OPENAI_API_KEY`; vector cases may skip or return graceful disabled errors when embeddings are unavailable.
