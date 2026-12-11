# Problems a team has, and where to look

Start with the first check in the row. Stop when you find the cause and fix it. A code such as
`DBN-AUD-101` is the audit finding for it.

## Charts and data

| People say | Check first | Usual cause and fix |
|---|---|---|
| Everything shows an error since today | **Data > Datasources > Test connection** | The database password, address or rights changed (101). Is a firewall in front? [Allow Databrain's address](https://docs.usedatabrain.com/guides/datasources/allow-access-to-our-ip). |
| One chart shows an error | Open the chart and read the message | A table or column was renamed or removed (110). Sync, then fix the chart. |
| A chart nobody touched stopped | `list_datasources` | Someone turned off its datasource (102). |
| My new table or column is not there | The datasource's last sync | Sync it, then add the table to the datamart ([sync](https://docs.usedatabrain.com/guides/datasources/how-to-sync-a-datasource)). |
| The numbers are wrong | One number, one day | [Numbers that do not match](numbers-do-not-match.md) |
| It is slow | The slowest chart's query, in the database | Shorter default dates, fewer charts on the first screen, a prepared table for the heavy chart. |

## Seeing and editing

| People say | Check first | Usual cause and fix |
|---|---|---|
| I cannot see a workspace a colleague made | Is it private? Its owner sees it under **Private** | Only the person who made a private workspace can open it, Admins included ([private workspaces](https://docs.usedatabrain.com/guides/onboarding-and-configuration/create-a-private-workspace)). The owner exports its dashboards and imports them in a shared workspace. Do this before that person leaves: removing them deletes their private workspaces. |
| I cannot edit | Their role, in **Settings > People & Access** | Viewers only look. Roles can differ per workspace ([roles](https://docs.usedatabrain.com/guides/onboarding-and-configuration/roles-and-permissions)). |
| I changed it but others do not see it | Is it still a draft? | Save the dashboard (207). |
| My invite was refused | The email address | Use a work address. Free mail is refused. |

## Reports by email

| People say | Check first | Usual cause and fix |
|---|---|---|
| It stopped coming | The schedule, in **Report scheduler** on the dashboard | Five failures in a row pause it, often a closed mailbox (501). Fix the address and turn it on. |
| It never came | **Settings > Email Settings**, and whether the form asks for a client | No email connection is saved, or no client is picked ([schedule reports](https://docs.usedatabrain.com/guides/dashboards/report-scheduler)). |
| The table stops at 100 rows | The schedule's settings | Attach the CSV (503). |
| It comes at the wrong hour | The schedule's timezone | Set the team's timezone. |

## The AI app and Databrain

| People say | Check first | Usual cause and fix |
|---|---|---|
| It cannot connect, or a tool is missing | [Fix MCP problems](https://docs.usedatabrain.com/developer-docs/mcp-server/troubleshooting) | The role may not connect AI apps, or the access was not approved at sign-in. |
| It asks for a workspace | `whoami` | More than one is approved. Name one. |

## Not in this list

Look up the error code in [error codes](https://docs.usedatabrain.com/developer-docs/reference/error-codes).
Still stuck: write to support@usedatabrain.com with the error code, the time and the dashboard's
name. Leave out passwords, keys and customer data.
