# Move to a newer plugin

The old plugin keeps working, so the user picks the day. Move when a fix or a feature needs it.

## Which version

- **Databrain cloud:** the version the audit or `databrain_blueprint` names.
- **Your own server:** the version your server release names. A newer one can ask the server for
  things it does not have yet.

Use an exact version: no `^`, no `~`, no `latest`.

## Steps

1. **Find the version today.** Read the lockfile or the script address. Write it down: it is the
   way back.
2. **List what viewers use.** Open each dashboard and note it: filters, searching in a filter,
   clicking into a chart, expanding a chart, the rows under a chart, menus, downloads, PDF,
   saved layouts, custom colours, custom CSS.
3. **Move staging only.**
4. **Check the list**, as a viewer from each of two clients, in light and dark if the app has
   both. Mark each line same, better or missing.
5. **Anything missing?** Stop, keep the old version live, and send the line to
   support@usedatabrain.com.
6. **All good?** Release, and keep the old version ready for a week.

## Look twice at these

| Thing | Why |
|---|---|
| Custom CSS | Styles on internal class names can stop working. Public parts and theme settings are kept ([what can change](https://docs.usedatabrain.com/developer-docs/customize-embed/versioning)). |
| Table colours and number formats | Some saved settings are not drawn by the newer cards yet (DBN-AUD-203, 204). The audit lists the charts. |
| Long filters | Search for a value near the end of the list. |
| Rows under a chart | Open them on a chart made with custom SQL too. |

Updating again and again? The [hosted script](https://docs.usedatabrain.com/developer-docs/customize-embed/guides/upgrade-to-the-hosted-script)
brings plugin fixes without an app release. Check that your server release includes it first.
