# Sessions and Audit

## Sessions

The `sessions` table stores a SHA-256 hash of the browser cookie token, not the raw token. It records `user_agent`, `ip_address`, `expires_at`, `created_at`, and `last_seen`.

## Agent Runs

`agent_runs.agent_type` identifies what ran. Examples include AI workflows such as `summarize` and MCP write actions such as `create_page` or `archive_object`. The table stores input/output/error JSON and optional model/token/cost metadata.

## Object Revisions

`object_revisions` uses a monotonic `rev_num` per object and stores before/after JSON snapshots. Revision restore is exposed through `POST /api/v1/objects/{object_id}/revisions/{rev_id}/restore`.
