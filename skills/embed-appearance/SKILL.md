---
name: embed-appearance
description: Use when a Databrain customer asks to "set up Appearance", "match our brand in the embed", "move our CSS off class names", "switch to the hosted script", "turn on the new design", "upgrade our embed", or "update @databrainhq/plugin in our app", for a new embed or an existing one.
---

# Set up Appearance, the hosted script and the new design

The result is a branch in the customer's own repository, with one commit for each change, so their developer can keep
or drop each one. Every change is opt-in. Nothing that works for their end users today may break.

You change only the customer's app code. Guest token minting, tenancy settings, saved themes and Databrain server
settings stay as they are. If a step needs one of them changed, stop that step and tell the user what and why.

Words for the user: say **hosted script** for the one-line script from `cdn.usedatabrain.com`, **new design** for the
new cards, filters and menus, **new charts** for the new chart engine, and **Appearance** for the theme, `hide` and
named parts. Keep attribute names, flags and URLs in code.

## Requirements

| Needs | Missing? |
| --- | --- |
| An MCP server that lists `check_embed_tenancy` | Say so and stop before any edit. |
| `databrain_audit` on that server | Run the rest, report that the audit checks did not run, and leave `embed_ui_v2_master` off. |
| Read and write access to the app repository | Stop. Give the user the steps of this skill to do by hand. |
| A browser that can open the app signed in as a test user | Make the edits, and report that the screenshots in step 5 were not taken. |

## 1. Check first

1. Call `whoami`. Read the repository and fill `hostApp` as the [app code checks](../audit-databrain/references/app-code-checks.md)
   say: how the plugin loads, the exact version, the token route, `window.dbn.baseUrl` or a `base-url` attribute,
   and the CSP. Note every import from `@databrainhq/plugin` (`/web`, `/standalone`, `/data`, types).
2. **No embed in the app yet:** follow the [embed skill](../embed-dashboard/SKILL.md) to its tenancy preflight and
   server token route first. Then continue here at step 2. A new embed has no old shapes, so skip the rest of step 1.
3. **An existing embed:** call `databrain_audit` with `hostApp`. Fix nothing yet. Keep the findings and the sources it
   could not read.
4. For each embed the app renders, call `check_embed_tenancy` with the token scope the app sends today. Read the
   result as the [tenancy preflight](../embed-dashboard/references/tenancy-preflight.md#when-to-pause) says. Save it:
   you compare it in step 5.
5. Call `list_widgets` for each embedded dashboard as an inventory of its cards. It does not give table paging or
   Search settings. Check each card in Preview as customer, or ask the user, for these shapes:

   | Shape | What changes in the new design | Safe choice |
   | --- | --- | --- |
   | A table card that pages on the server and has Search or sort | With the new metric cards on, Search is hidden on server-paged tables. Sort applies to the loaded page only. | Leave `embed_ui_v2_metric_cards` and `embed_ui_v2_master` off for that dashboard. Turn on other parts one at a time. |
   | A saved table whose end users use Search | With only `embed_ui_v2_filters`, the dashboard keeps the current cards and Search works. | Same as above. |
   | A `<dbn-metric>` on the same page as a `<dbn-dashboard>` in the new design | The metric also gets the new charts. On some plugin releases its axis numbers also change to the short form (12K). | Check the metric's chart settings like a card in the next row, and compare its numbers before and after in step 5. |
   | A card listed under `DBN-AUD-203` or `DBN-AUD-204`, or a saved setting such as a tooltip label or table colour rules | The new cards or the new charts do not draw that setting yet. | Check the card in Preview as customer before you turn on the new design for that dashboard. |
   | App CSS or tests that select class names inside the embed (the search in step 4.4) | The new design draws different markup, so these rules can stop matching. Step 4.4 moves them only on a plugin with named parts. | List each selector, and compare the elements it styles in step 5. |

   Mark each card you could not check as unverified. A dashboard with an unverified card, or a chart setting that the
   new charts do not draw, stays on its current design: no `ui-version` at all, because any flag with
   `ui-version="v2"`, even filters only, also turns on the new charts. Leave `embed_ui_v2_master` off when the audit
   could not read the Migration assistant or usage signals. On a page with more than one dashboard, one dashboard
   with `ui-version="v2"` turns on the new charts for every `<dbn-dashboard>` and `<dbn-metric>` on the page: keep every
   dashboard on that page on its current design until all of them, and each metric, pass.
6. Warn the user, in plain words, for each dashboard with one of these shapes. Name the dashboard and the card.
   Continue only for the dashboards and parts the user chooses.
7. A `blocks_users` or `exposure_risk` finding, or an `unscoped` metric, stops the work for that embed. Report it and
   leave the fix to a separate task the user asks for. Appearance and an upgrade do not fix tenancy.

## 2. Load the plugin

Pick one path for each app. Only one copy of the plugin may register the tags on a page.

**Hosted script.** One tag that asks Databrain which plugin release this company gets and loads it from
`cdn.usedatabrain.com`, so the app gets fixes without a redeploy. Use it only when all of these are true:

- The app is on Databrain cloud. A self-hosted Databrain keeps the npm path.
- The page does not use proxy authentication (`isEnableProxyAuth`, `window.dbn.proxyAuthUrl`). The hosted script
  needs the token on the element, so a proxy page keeps the npm path.
- Databrain has turned the hosted script on for this company. Ask the user. `curl -sI
  https://cdn.usedatabrain.com/loader/v1/loader.js` returning `200` proves only that the file is there.
- The staging check proves the company's own runtime. On a staging branch, remove every other registration of the
  Databrain tags first, or the script stops with `DUPLICATE_PLUGIN` while npm draws the page. Then, in a fresh browser
  context with the app's own origin, region and current guest token: `POST <API origin>/loader/v1/manifest` answers
  `200` with a JSON body, the browser loads the runtime that body names (its `url`, or its `fallback.url` in a
  browser that cannot check import-map integrity), and the dashboard draws. A dashboard drawn from any other runtime
  file, even from the same CDN folder, is the built-in fallback, not a pass.

Then, on each page that switches:

```html
<script src="https://cdn.usedatabrain.com/loader/v1/loader.js" async></script>
```

- Remove only the import that registers the tags (for example `import '@databrainhq/plugin/web'`). Keep the
  dependency while any code imports `@databrainhq/plugin/data`, its types, or another entry.
- Outside the US region: set `window.dbn.baseUrl` before the tag, or add `data-api="<API origin>"` to it. A
  `base-url` attribute on the element alone is read too late for the hosted script.
- CSP: keep the API origin in `connect-src`, and add `https://cdn.usedatabrain.com` to `script-src` and
  `connect-src`. Add sources, never remove one.
- The file changes between releases, so an `integrity` hash on this tag would block it. The script checks the hash of
  every plugin file it loads.
- `data-dbn-pin="<version>"` asks for one published release. A company pin set by Databrain wins over it, and during
  an outage with no cached copy the script can load the public stable release. A team that needs the same bytes every
  time keeps the npm path.
- Keep the npm path in the pull request body as the rollback.

**npm.** The default today. Keep the registration import, and install an exact version, no `^` or `~`, with the
app's own package manager: `npm install --save-exact`, `pnpm add --save-exact` or `yarn add --exact`
`@databrainhq/plugin@<version>`. Choose the version from the app's own registry
(`npm view @databrainhq/plugin versions`). A self-hosted Databrain uses the plugin version its release notes name. A
new embed installs the current exact version the same way.

- From 0.16.x to 0.17.0 or later: the plugin no longer writes the `configData` and `ishideSidebar` keys to
  `localStorage`. Search the app for them. Move each read to the `dbn:embed-config` event on `document`
  (`event.detail.config`, `event.detail.ishideSidebar`), which 0.17.0 and later send on each load.

**Check what the chosen plugin supports.** The new design needs 0.17.0 or later. For each step in section 4, check
the installed package itself, because the styling contract may not name a released minimum yet. For example,
`grep -rl 'sizing-mode' node_modules/@databrainhq/plugin/dist` for auto height, `datePresets` for the `hide` keys,
`"Brand"` for the Brand chart palette, and a `./parts` entry in its `package.json` `exports` for named parts. On the hosted script, check the same features
on the company's runtime in the staging check. A feature you cannot find counts as unsupported: skip that step, keep
the working setting, and list it in the report.

## 3. Turn on the new design

On `<dbn-dashboard>`, add `ui-version="v2"` with `embed-flags`. Skip the dashboards step 1 keeps on their current
design. Use `'{"embed_ui_v2_master":true}'` only for dashboards that passed step 1 with no shape and no unverified
card. For a dashboard with a table shape whose charts you checked in the new design, name the parts, for example
`'{"embed_ui_v2_filters":true}'`. `ui-version="v2"` alone turns on the new charts on that dashboard, whatever the
flags say.

## 4. Set up Appearance

One commit for each item. Use only the names in the
[styling contract](../embed-dashboard/references/styling-contract.md), and only the features the check in section 2
found. Skip the rest, keep the current setting, and list it in the report.

1. **Brand colour and compact spacing**: the fields are `dashboard.ctaColor`, `chart.selected: "Brand"` and
   `general.density: "compact"`. Take the colour from the app's own CSS or Tailwind tokens. On a plugin without the
   Brand chart palette, add only `dashboard.ctaColor`: `chart.selected` names a palette that is not there, and the
   charts drop to the default colours. List `chart.selected` and `general.density` as skipped.
   - A `<dbn-dashboard>` with `theme-name`: add `admin-theme-options` with only these fields. On 0.17.0 or later they
     merge over the named theme and change only these fields, on this page. A 0.16.x plugin uses the named theme as
     it is and ignores them: skip the edit there and list it.
   - A `<dbn-dashboard>` that already passes `admin-theme-options`: add the fields to that object and keep every other
     field.
   - A `<dbn-dashboard>` with neither uses the data app's default theme, and a new inline object replaces it. Skip
     the edit. Tell the user they can set **Brand color**, the **Brand** chart palette and density in the Theming
     screen, and that this changes every embed on that theme.
   - A `<dbn-metric>` takes a saved theme by `theme-name` only. Pick an existing saved theme, or skip and explain.
2. **Height**: `sizing-mode="auto"` when the page should scroll, not the embed. Remove any fixed height the app sets on
   the element. Listen for `dbn-height-change` (`event.detail.height`) where a parent box or an iframe must follow it.
3. **`hide` in place of old hide flags**: use the [hide table](../embed-dashboard/references/styling-contract.md#hide-controls).
   Move a flag only when its key hides exactly the same controls, and keep the other keys of the `options` object.
   `hide` wins over every `enable*` flag: `download` also hides CSV, email CSV, ZIP and PDF, so an app that hides only
   PNG keeps `disableDownloadPng`.
4. **Named parts in place of class names**: search the app's CSS and tests for classes from inside the embed, for
   example `grep -rnE '\._[A-Za-z-]+_[a-z0-9]{5}_[0-9]+|\.dbn-[A-Za-z-]+|\.cta-primary' <app source>`. The pattern can
   also match the app's own names: keep only selectors that reach into the embed. For each one, open the element it
   styles and pick the part for that exact element from the 58
   [public parts](../embed-dashboard/references/styling-contract.md#public-parts), using only the CSS that part lists.

   | Class name | Style with | Select in tests |
   | --- | --- | --- |
   | A hashed name such as `._popover_decz1_14` on the date picker | `:is(dbn-dashboard, dbn-metric, #dbn-portal, [data-dbn-embed-portal])::part(date-filter-menu)` | `[part~="date-filter-menu"]` |
   | `.dbn-card-element`, `.dbn-metric-card-container` | `:is(dbn-dashboard, dbn-metric)::part(card)` | `[part~="card"]` |
   | `.dbn-metric-card-title` | `:is(dbn-dashboard, dbn-metric)::part(card-title)` | `[part~="card-title"]` |
   | `.cta-primary` | `:is(dbn-dashboard, dbn-metric, #dbn-portal, [data-dbn-embed-portal])::part(button-primary)` | `[part~="button-primary"]` |

   `.dbn-selectBox` sits on more than one element: the filter wrapper is `filter`, a number filter's label is
   `filter-label`. A [state](../embed-dashboard/references/styling-contract.md#part-states) adds `<part>--<state>`.
   Axis titles, grid lines and tick marks are drawn on a canvas: use the theme's `chart.axis` fields. Keep a rule with
   no matching part, and list it in the report.

## 5. Prove it

1. Run the app. Take a screenshot of each embedded page before and after, same route, theme and viewport, signed in as
   the same test user. Keep tokens out of every screenshot.
2. Call `check_embed_tenancy` again with the same token scope, and read it the same way. Report any change, and every
   item that stays unverified.
3. Compare the shapes from step 1 in the after screenshots: Search on tables, metric numbers and charts next to a
   dashboard in the new design, and the elements the app's CSS styles by class name.
4. Open a pull request in the customer's repository for their developer. The body lists each commit, the before and
   after screenshots, the warnings from step 1, the skipped and unverified items, and the rollback.

Report: what changed, what you verified, what you skipped or left unverified and why, and the pull request link.
