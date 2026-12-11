---
name: author-dashboard
description: Use when a user asks to create or build a Databrain dashboard from a datamart. Triggers on "build a dashboard", "make a sales dashboard", and "turn this datamart into charts".
---

# Author a Databrain dashboard

## Requirements

Use a connected Databrain MCP server with `list_datamarts`, `get_semantic_layer`, `generate_dashboard_tiles`, `create_dashboard`, and `get_dashboard`. If a required tool or service token is missing, name it and stop before a write.

## Workflow

1. Resolve the target `workspaceName`. It is required on every Dashboard create and read call.
2. Call `list_datamarts`, then `get_semantic_layer` for the selected datamart. If the semantic layer is empty, populate it with the available semantic-layer tools before you draft queries.
3. Draft a useful tile list. Use unique lower-case hyphenated tile ids. Keep every tile inside the 12- or 24-column layout. Prevent overlap. A Tile is one input entry. A Widget is the chart persisted from it.
4. Call `generate_dashboard_tiles` with `workspaceName` and one request per Tile. Read every generation result. Refine a failed query or chart choice before you continue.
5. Create one UUID v4 `idempotencyKey`. Keep it unchanged for this create attempt and all validation or transport retries.
6. Call `create_dashboard` with `workspaceName`, the UUID, `schemaVersion: 1`, the title, layout, and generated tiles. A Dashboard is workspace-scoped and has no `clientId`.
7. Read the complete `tileVerdicts` array. If any entry has `ok: false`, treat the 422 as an atomic failure: nothing was created. Repair only the failed Tiles and submit the full list again with the same `idempotencyKey`. Never assume partial success.
8. On success, call `get_dashboard` with the returned `dashboardId` and the same `workspaceName`. Confirm the saved title, layout, tile ids, queries, chart types, and positions.
9. Create or resolve an Embed for the target `clientId`, then run the `embed-dashboard` workflow. If the `clientId` or framework is missing, ask for it. Do not call the work done until `get_demo_link` returns a demo URL. Return that URL with the verified Dashboard id.

## Retry rules

- Reuse the same UUID for a lost response, an identical retry, or a repair after blocked tile validation.
- Use a new UUID for a new Dashboard request.
- A 409 for the same key with a different accepted body is a caller error. Stop and inspect the request.

Use these names exactly: Dashboard, Embed, Widget, Tile, and Metric. Never call `create_workspace_dashboard`.
