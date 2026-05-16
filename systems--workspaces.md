# Workspaces

Workspaces let a user arrange 1-4 panes and save the layout in Postgres.

## Data Shape

`workspaces.layout_json` validates through `WorkspaceLayout` and `WorkspacePane` in `schemas/workspace.py`.

| Field | Meaning |
| --- | --- |
| `panes` | One to four panes, each with id, object id, object kind, and size percentage. |
| `active_pane_id` | Pane receiving active operations. |
| `split` | Required for multi-pane layouts: horizontal or vertical. |

## Public Endpoints

| Endpoint | Purpose |
| --- | --- |
| `POST /api/v1/workspaces` | Create saved layout. |
| `GET /api/v1/workspaces` | Paginated list. |
| `GET /api/v1/workspaces/{workspace_id}` | Fetch and update `last_used_at`. |
| `PATCH /api/v1/workspaces/{workspace_id}` | Update name, metadata, or layout. |
| `DELETE /api/v1/workspaces/{workspace_id}` | Soft delete. |
| `POST /api/v1/workspaces/{workspace_id}/restore` | Restore. |

Frontend pieces include `WorkspaceLiteProvider`, `PaneContainer`, `ObjectPaneViewer`, `PagePaneView`, `SourcePaneView`, `LinkPaneModal`, and `WorkspaceNameModal`.
