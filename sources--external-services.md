# External Services

| Service | Use | Required? | Failure Behavior |
| --- | --- | --- | --- |
| OpenAI | Chat completions, JSON extraction, embeddings | Only for AI/vector features | AI endpoints return 503; hybrid search falls back when embeddings disabled. |
| YouTube oEmbed/transcripts | YouTube source metadata and captions | Only for YouTube ingestion | Worker marks source error or stores partial metadata. |
| Web pages | Web source ingestion | Only for web sources | URL safety validation first; fetch errors are source errors. |
| Qdrant | Local vector index | Optional for startup | API starts with degraded vector behavior if unavailable. |

No Anthropic API key is wired into current code. Anthropic/local LLM support is future-facing in docs and abstractions only.
