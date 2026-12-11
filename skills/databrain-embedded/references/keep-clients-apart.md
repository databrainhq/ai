# Ways to keep clients apart

Find the row that matches the setup today. Every row here is a supported way. Repair the one the
company uses. A company can use more than one, so check each dashboard. A `clientId` that is the
same for every viewer keeps nobody apart: look for the filter (row C).

| What you see | It is |
|---|---|
| The token has a `clientId`, and clients share tables with a client column | [A. Client column](#a-client-column) |
| The token's `clientId` is the name of a schema or a database | [B. A database for each client](#b-a-database-for-each-client) |
| The token carries a filter value (`dashboardAppFilters` or `appFilters`) that picks the client | [C. Filter in the token](#c-filter-in-the-token) |
| Each client has its own dashboard, or the SQL names one client | [D. A dashboard for each client](#d-a-dashboard-for-each-client) |
| One install serves many clients, and dashboards are copied between them on purpose | [E. Copied dashboards](#e-copied-dashboards) |
| Every client is meant to see the same numbers | [F. Shared on purpose](#f-shared-on-purpose) |

Two things are true for every row. The client comes from the signed-in session on the user's
server, never from the browser. And the proof is the same: two viewers from two clients, same
page, each with only their own rows.

`check_embed_tenancy` gives advice before that proof. Call it for each embed, with the scope the
user's server really sends and made-up values. Not connected? Read the token code, then do the
proof.

## A. Client column

**Good looks like:** tenancy is set on the datamart, every table with client rows has its client
column, and each chart has the client filter.

**Check:** `check_embed_tenancy`. In the app, open the data app's **Tenancy** tab: it shows what a
client gets on each surface.

| Found | Fix |
|---|---|
| One chart shows every client | Add the client filter to that chart, or confirm it is shared on purpose |
| The embed is right, reports or AI answers are not | Move the client column from the embed to the datamart |
| Many charts to fix | [Automatic client scope](https://docs.usedatabrain.com/guides/datasources/automatic-client-scope), if the setup meets its conditions. Test each chart first: a query it cannot scope is refused. |

Docs: [keep each client's data separate](https://docs.usedatabrain.com/guides/datasources/keep-client-data-separate).

## B. A database for each client

**Good looks like:** tenancy is Database or Multi-database, and `clientId` is exactly the schema or
database name.

**Check:** `list_tenants`, then compare with what the server sends.

| Found | Fix |
|---|---|
| A new client gets an error | Their database is not known yet: sync the datasource, then check the name |
| One client has errors, others work | Their tables or columns differ from the rest |

Docs: [tenancy levels](https://docs.usedatabrain.com/developer-docs/tenancy-model).

## C. Filter in the token

**Good looks like:** every place that makes a token sends the filter, for every dashboard on the
page, with the name the dashboard uses.

Keep this way when it works. It does not need a client id in the charts. The token call itself
asks for a `clientId`: keep the value the app sends today.

**Check:** search the app for every guest token call, such as a mobile page, an admin page or a
report job. List which filters each one sends, and what each does for a person with no client.
Then `check_embed_tenancy` with those filters.

| Found | Fix |
|---|---|
| A page makes a token without the filter | Send the same filter from that page. Put the token code in one shared function. |
| A signed-in person has no client | Refuse to make the token, so an empty filter is never sent |
| PDF or reports are refused (505) | Give the charts a metric app filter too, and send `params.appFilters`, one entry for each chart |
| A chart lost its filter after it was rebuilt | The filter was tied to the old chart's id. Use the dashboard filter by name. |
| The user wants a second layer | Add the client column to the datamart as well, test, and keep the filter |

Docs: [dashboard filters from the token](https://docs.usedatabrain.com/developer-docs/helpers/dashboard-app-filter),
[metric filters from the token](https://docs.usedatabrain.com/developer-docs/helpers/metric-app-filter).

## D. A dashboard for each client

**Good looks like:** each token allows only that client's dashboards (`params.allowedEmbeds`).

**Check:** list the embeds, and which ones each client's token allows.

| Found | Fix |
|---|---|
| A token allows more than the client's own dashboards | Narrow `allowedEmbeds`, from a list on the server |
| A renamed embed stopped opening | The old name is still in `allowedEmbeds` |
| The same change is made in many copies | Offer one dashboard with a client filter for the next new client, and keep the copies |

## E. Copied dashboards

A shared template is copied to many clients, or between environments. Roles often live in the
company's own system, which makes a token for each viewer.

**Good looks like:** a copy brings the layout and charts, and the token still decides the rows.

**Check:** copy one dashboard to a test client and open it as that client.

| Found | Fix |
|---|---|
| Copying between clients works on one page only | It is set in that page's token. Set it on the embed instead. |
| A copied chart shows the source's rows | Tie the chart to the client filter |
| Copied ids change on each release | Import with mode `replace`: it keeps the same ids ([import and export](https://docs.usedatabrain.com/guides/dashboards/import-export-dashboard)) |

Copying between clients is off by default. Turn it on only for an admin who asks for it by name.

## F. Shared on purpose

Benchmarks, price lists, public data. Ask the user to confirm it per dashboard, and write the
answer on the setup card so the next check does not ask again.

## The user wants to move to another way

1. Add the new way next to the old one. Remove nothing.
2. In staging, compare every chart for two clients: same rows before and after.
3. Release it. Watch for errors for a week.
4. Take out the old way last, with its own yes.
