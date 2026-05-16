# Patterns and Conventions

## Backend

- Keep routers thin; put logic in `services/api/app/services`.
- Use SQLAlchemy 2 async sessions in the API.
- Use `metadata_` on ORM models and expose `metadata` through Pydantic aliases.
- Validate object kinds in code through `VALID_OBJECT_KINDS`.
- Filter normal queries with `deleted_at IS NULL`.
- Enqueue reindex jobs after content changes that affect search.

## Frontend

- Add API functions in `lib/api.ts` and reusable SWR hooks in `lib/hooks`.
- Keep components domain-scoped: `components/projects`, `components/workspace`, `components/search`, etc.
- Use existing UI primitives in `components/ui`.
- Use `objectRouting.ts` for object-kind navigation.

## Agents

- Do not directly mutate Postgres or the filesystem when API/MCP routes exist.
- Do not expose secrets through API or MCP responses.
- Every agent write must be audited.
