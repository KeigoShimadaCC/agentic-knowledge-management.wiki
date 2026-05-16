# Audit and Revisions

Agent and AI changes are auditable. `agent_runs` records what ran; `object_revisions` stores before/after snapshots for object mutations.

## Tables

| Table | Purpose |
| --- | --- |
| `agent_runs` | Tracks agent type, status, input, output, error, model, token/cost fields, timestamps. |
| `object_revisions` | Per-object revision number, changed_by, optional agent_run_id, before_snapshot, after_snapshot. |

## Write Wrapper

`services/api/app/services/audited_write_service.py` coordinates MCP writes:

1. Check Redis sliding-window rate limit with `check_and_increment`.
2. Create an `agent_runs` row.
3. Snapshot target object if mutating.
4. Run the service function.
5. Create `object_revisions` for object mutation.
6. Mark the agent run done or failed.

MCP write endpoints commit only on success. Rate-limit rejections happen before database writes.
