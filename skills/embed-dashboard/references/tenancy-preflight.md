# Tenancy preflight and token route

Use `check_embed_tenancy` on the exact embed text ID from `create_embed` or `list_embeds`. In hosted MCP, name the granted workspace if there is more than one. The tool checks saved datamart mode and tenant-column mappings, the effective dashboard's saved metrics, and optionally the scope that the host server proposes to send.

For a dashboard-level filter, pass its actual dashboard ID and the configured slot name. For example:

```json
{
  "embedId": "orders-embed",
  "dataAppName": "Orders",
  "proposedToken": {
    "params": {
      "dashboardAppFilters": [
        { "dashboardId": "orders-dashboard", "values": { "org_id": "fixture-org-a" } }
      ]
    }
  }
}
```

Use representative values of the same type as the server will send. For metric-level filters, pass `params.appFilters` with the saved metric ID and its `values` object. For client-placeholder scope, pass the proposed `clientId`. Supply only these scope parameters. Do not send a real token or API key. An omitted proposal returns expected parameter paths for inspection. Check an explicit proposal before implementing the route, including an empty object if the user intends to pass no tenant parameters.

| Metric scope | What to tell the user |
| --- | --- |
| `client_placeholder` | This metric has a client placeholder. Provide the server-derived client ID to confirm its scope. |
| `token_app_filter` | An app filter supplied by the guest token scopes this metric. A client ID can be absent if app filters and fixed scope cover every metric. |
| `fixed_org_literal` | This metric is fixed to the reported org value. Verify that this is the intended audience for this dashboard. |
| `unscoped` | This metric has no established tenant scope. Pause the embed workflow and get a fix or an explicit decision to share it. |

When the advisory provides `incompleteReasons`, use each metric name and reason as a warning. A reason without a metric applies to the dashboard.

## When to pause


Ask how the signed-in host user maps to a server-derived `clientId`, named token app filters, or intentionally shared data. Use `check_embed_tenancy` for each exact embed text ID with the proposed guest-token scope and representative values. If you first inspect `token.expectedParams`, rerun with the actual proposed scope. Matching app filters can scope metrics without a client ID.

Include all applicable scope fields together in the proposal, using `clientId`, `params.appFilters`, and `params.dashboardAppFilters`. Mint with the same scope from the host's server-side mapping. For the data-app mint, add the authorized embed allowlist in `params.allowedEmbeds` alongside those scope fields.

Auto client scope is the guest token setting `params.accessPermissions.isAllowAutoClientScope: true`, set in the host server's own `POST /api/v2/guest-token/create` request. The typed `generate_guest_token` parameters do not carry it (only its raw `body` does), and `check_embed_tenancy` does not read it, so keep that scope unverified until an authorized viewer checks the rows. It filters each datamart table by its client column and refuses any other read with E1004. A datamart table with no client column is read as shared, but a chart that reads only shared tables can still be refused by the server's guest metric scope check, so ask the user to confirm that this data is shared on purpose. On an embed made in the app (empty saved table list) it works only when the datamart itself declares TABLE tenancy with a client column (tenancy inherited from the datasource or workspace is refused), the declared tenant table has a client column, at least one datamart table has a client column, the workspace has one datasource and one datamart, and the query runs on the datamart's own datasource. A table outside the datamart is refused, except when no datamart table maps a client column or has a `client_id` column, the SQL has no WITH followed by UNION, EXCEPT or INTERSECT, the embed's table list was written by the v2 API, the read runs on PostgreSQL on the datamart's datasource, every relation is a plain table (not a view, materialized view, or partitioned or inherited parent), and no column has a tenant-like name (such as `client`, `tenant`, `org`, `company`, `account`, `customer` or `user`, alone or with a suffix like `_id`) or a configured tenancy key name. PostgreSQL checks that shape when the read runs; if the check fails, the read is refused with E1004. Do not suggest auto client scope outside these shapes; use a mapped client column with `clientId` instead.

Review client placeholders, matching token app filters, fixed org literals (show the value), and unscoped metrics. For every metric marked `unscoped`, including in a partial result, name it, explain the finding, and ask the user to choose: add the client placeholder, scope the table, or confirm “this data is shared on purpose”. Record each decision, recheck after a fix, and evaluate shared metrics for each dashboard.

Give the user a warning for every item in `incompleteReasons`, including when the status is `complete`. Name each affected chart and explain its reason in plain language. Give any dashboard-level warnings as well. Older deployments may omit some or all reasons in an `incomplete` result. Report missing details and keep that scope unverified. Ask the user to verify the affected scope with an authorized viewer. Setup can continue without waiting for this verification. Preserve the advisory status and mark each affected scope unverified, including one with an entry in `metrics`.

Pause token wiring and test minting if the check is `unavailable`. Report what needs to be checked. A `complete` result with an empty metric list leaves row verification pending. Recheck when the metric set or proposed token scope changes.

Continue setup after resolving every reported `unscoped` metric and sharing any advisory warnings.


This advisory informs the integration workflow. Authorization and tenant membership are enforced by the existing token, dashboard, report, and export paths.

## Server token route

1. Authenticate the host request and look up the signed-in user's confirmed mapping on the server. Check the user's membership and authorization for the requested embed. Use a server-owned embed allowlist, configured data app, and server-derived filter slots and values. Never forward a browser-provided `clientId`, app filter, data-app name, or unchecked embed ID to a mint endpoint.
2. Keep `DATABRAIN_API_TOKEN` in server-only configuration. For a data-app API-token request with a confirmed client ID, use `POST /api/v2/guest-token/create` with the API key and data app name. Copy the proposed scope shape into the mint request, including `clientId` and any `params.appFilters` and `params.dashboardAppFilters`, and add a narrow `params.allowedEmbeds`. Set a short expiry and only the required permissions. `generate_guest_token` is available for a controlled check of this API path after the preflight and requires a client ID.
3. For an app-filter-only token, preserve the existing authorized issuance path and forward the confirmed filter scope. The data-app v2 mint API has its own existing required string field for `clientId`. A successful preflight without a client ID does not change that API requirement. If that is the only available mint path and no suitable existing request shape is confirmed, report the integration dependency. Never invent a client ID to satisfy the API.
4. Return only the short-lived guest token to the authorized browser with `Cache-Control: no-store`. Render the configured `<dbn-dashboard>`. Test with two owned host users mapped to different tenants. Confirm the displayed row labels belong to the expected tenant in each session. Keep tokens and credentials out of source, logs, and screenshots.
