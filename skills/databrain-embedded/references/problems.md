# Problems viewers have, and where to look

Start with the first check in the row. Stop when you find the cause, fix it, and test as that
viewer. A code such as `DBN-AUD-310` is the audit finding for it.

## The dashboard does not load

| Viewers say | Check first | Usual cause and fix |
|---|---|---|
| Blank for everyone | The browser console on that page | A security policy (CSP) blocks Databrain (310): allow the address it names. Or the app calls the wrong region (309): set the API address. |
| Works on localhost, blank on the live site | The allowed domains in the data app's settings | Add the live domain. `UNAUTHORIZED_ORIGIN` says the same thing. |
| Loads, then stops after a while | What the page does when `expireAt` passes | The page never gets a new token. Ask the token route again before that time. |
| Some clients get an error | The `clientId` sent for one of them, next to `list_tenants` | The id is unknown to Databrain, has another type, or that client is new (`CLIENT_ID_ERROR`). |
| "Not allowed" after a rename | `allowedEmbeds` in the token | The old name is still in the list (306). |
| Every chart fails since today | **Data > Datasources > Test connection** | The database password, address or rights changed (101). |
| One chart fails for everyone | Open the chart in Databrain | A table was renamed or removed (110). Sync the datasource, then fix the chart. |

## The data is wrong

| Viewers say | Check first | Usual cause and fix |
|---|---|---|
| We see another company's rows | `check_embed_tenancy` for that embed | Say so at once (step 3 of the skill). Then [keep clients apart](keep-clients-apart.md). |
| One client's chart is empty | That client's rows in the database, same dates | Often there are no rows. Compare with a client that works. |
| Days or hours are off | `params.timezone` in the token | Send a zone name such as `Asia/Kolkata` ([viewer's timezone](https://docs.usedatabrain.com/developer-docs/solutions-alchemy/guest-token-timezone)). |
| Charts vanished for one client only | Whether the token lets viewers manage metrics or change the layout | Someone at that client hid them, often with a shared login. Bring them back in **Data Studio > Build > Archived Metrics > Archived by client** ([how](https://docs.usedatabrain.com/guides/metric/archive-unarchive-metric-card)). Then set `isEnableManageMetrics`, `isEnableArchiveMetrics` or `isEnableCustomizeLayout` to `false` in the token for viewers who should not have it. |
| The numbers do not match our app | The same chart for one client, same dates | Different dates, filter or timezone. Compare one number at a time. |
| Our new version of the dashboard does not show | The dashboard in Databrain | The draft was not saved (207), or the page shows another dashboard (206). |

## Filters

| Viewers say | Check first | Usual cause and fix |
|---|---|---|
| I cannot find a value | How many values the filter has | More than 500, on an old plugin (205). [Move to a newer plugin](newer-plugin.md). Cannot move yet? support@usedatabrain.com can turn on paging for that filter. |
| The list is empty | Where the filter takes its values from | Its table is not in this workspace (109). |
| Filters are slow | How long the filter's own query runs in the database | The query scans a big table. Point the filter at a small table of values. |
| Picking a value breaks a chart | The columns the filter applies to | The column is missing in that chart's data (402). |

## Slow dashboards

1. Open the same dashboard in Databrain, for the same client. Fast there and slow in the app: the
   cause is the page or the token call.
2. Slow in both: find the slowest chart and run its query in the database.
3. Usual fixes, easiest first: a shorter default date range, fewer charts on the first screen, a
   prepared table for the heavy chart, a database index on the client column and the date.

## Downloads and reports

| Viewers say | Check first | Usual cause and fix |
|---|---|---|
| The PDF is refused | Which filters the token sends | A filter has a value for the dashboard and none for the charts (505). Give the charts a [metric app filter](https://docs.usedatabrain.com/developer-docs/helpers/metric-app-filter) too, and send it in `params.appFilters`. |
| The file has fewer rows than the chart | The chart's row limit | Raise the limit, or use the CSV download (506). |
| The emailed table stops at 100 rows | The schedule's settings | Attach the CSV (503). |
| The weekly report stopped | The recipient's address | Five failures in a row pause a report (501). Fix the address and turn it on. |
| "View underlying data" is empty | The plugin version | Older than 0.16.84: [move to a newer plugin](newer-plugin.md). |

## Not in this list

Look up the error code in [error codes](https://docs.usedatabrain.com/developer-docs/reference/error-codes).
Still stuck: write to support@usedatabrain.com with the error code, the time, the plugin version
and the page. Leave out keys, tokens and client data.
