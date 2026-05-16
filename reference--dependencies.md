# Dependencies

## Root Tooling

| File | Purpose |
| --- | --- |
| `package.json` | Root pnpm workspace scripts. |
| `pnpm-workspace.yaml` | JS workspace configuration. |
| `pyproject.toml` | uv workspace members and shared Ruff settings. |
| `uv.toml`, `uv.lock` | Python workspace lock/config. |

## Python Packages

| Project | Key Runtime Dependencies |
| --- | --- |
| `kos-api` | FastAPI, uvicorn, SQLAlchemy async, asyncpg, Alembic, Pydantic, Redis, RQ, bcrypt, python-jose, OpenAI, Qdrant client. |
| `kos-worker` | RQ, psycopg2-binary, SQLAlchemy, Redis, aiofiles, pypdf, Pillow, filetype, httpx, BeautifulSoup4, youtube-transcript-api, OpenAI, Qdrant client. |
| `kos-mcp` | `mcp`, httpx, Pydantic, pydantic-settings. |

## Frontend Packages

Key runtime dependencies include Next.js 14, React 18, Tiptap, Radix UI primitives, SWR, cmdk, date-fns, jspdf, lucide-react, next-themes, class-variance-authority, clsx, and tailwind-merge.
