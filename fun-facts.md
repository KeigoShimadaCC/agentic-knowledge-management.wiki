# Fun Facts

| Fact | Why It Helps Maintainers |
| --- | --- |
| `metadata` is named `metadata_` on SQLAlchemy models | `metadata` is reserved by DeclarativeBase; Pydantic aliases expose the public name. |
| `tests/dummy_pkg` is intentional | It is a Hatchling placeholder; do not import from it or add real code there. |
| Host Postgres is `127.0.0.1:5433` | The container still uses `postgres:5432`; confusing these breaks tests and MCP smoke. |
| `SESSION_SECRET` is reserved | Current sessions use opaque DB-backed tokens, not signed cookies. |
| `sk-test-stub` is special | The API returns canned E2E summaries without an OpenAI network call. |
| Kuzu folders exist in setup | Graph traversal is currently Postgres-backed; Kuzu remains future/derived. |
| The wiki repo is separate | GitHub Wiki content lives in `agentic-knowledge-management.wiki.git`, not the main repo. |
