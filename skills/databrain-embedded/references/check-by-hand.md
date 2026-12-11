# Check by hand

For when Databrain is not connected to the AI app, or the audit says a source is `not_available`.
Common reasons: an older version on your own server, or the Migration assistant is not on for the
company (support@usedatabrain.com can turn it on).

Ask the user to look, one line at a time, and note the answer. Menu names can differ a little on
older versions.

| # | Where | Good looks like |
|---|---|---|
| 1 | **Data > Datasources**, then **Test connection** | Every one that is in use passes |
| 2 | The data app's **Tenancy** tab | Every row is scoped to the client, or shared on purpose |
| 3 | A dashboard in Databrain, with one client picked | No "shows all clients" notice. It is a hint, so still do line 8. |
| 4 | The data app's settings, allowed domains | Every live site is listed. `localhost` is in the test app only. |
| 5 | Your app: the code that makes the guest token | It runs on the server, takes the client from the signed-in session, and keeps the API key there |
| 6 | Your app: the line that loads the plugin | An exact version |
| 7 | Your app: the API address | Your own region or server, or no address on the US cloud |
| 8 | Two test viewers from two clients | Same page, each with only their own rows |
| 9 | Scheduled reports | Each one has a working address, and the last one arrived |
| 10 | **Settings > Diagnostics > Logs** | No errors that repeat |

Run your own server? Also do the
[health checks](https://docs.usedatabrain.com/developer-docs/self-hosted-health-checks).

In the report, mark these lines "checked by hand", and list any line the user could not open as
"not checked".
