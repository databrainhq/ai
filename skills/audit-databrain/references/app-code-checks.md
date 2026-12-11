# App code checks: how to fill `hostApp`

Read the user's app repository and pass what you find. Pass only facts, never a secret, a
token value, a client id value or customer data. Leave out missing facts unless a field documents an explicit unknown value.

| Field | Where to look | Value |
|---|---|---|
| `pluginImport` | `package.json` dependencies, `import '@databrainhq/plugin'`, `<script src=...plugin...>`, `@databrainhq/plugin/loader` | `npm`, `script_tag`, `loader` or `not_found` |
| `pluginVersionSpec` | the dependency range exactly as written, or the script URL | for example `^0.16.70`, `0.17.2`, `https://unpkg.com/@databrainhq/plugin/dist/webcomponents.umd.js` |
| `resolvedPluginVersion` | exact version verified against the existing npm registry from the lockfile, or against the same CDN response | omit it if the version or source is unsure, and keep file, Git, tarball, workspace or alias sources |
| `verifiedUpgradeVersion` | the recommended exact release after verifying it through the app's configured npm registry or the exact replacement script URL | omit if that source has no verified copy, even if the version exists on the public registry |
| `verifiedPinScriptUrl` | the exact replacement URL for a floating script, after checking that it loads `resolvedPluginVersion` | retain the scheme, CDN, file, query and fragment. Omit this if the replacement is unverified or contains a secret, and keep the working URL. |
| `tokenMint.found` | server code that calls `/api/v2/guest-token/create` (or `/guest-token/create`) | `true` when found |
| `tokenMint.sendsClientId` | the request body has `clientId` | `true` / `false` |
| `tokenMint.usesIsAllClient` | the body has `isAllClient: true` | `true` / `false` |
| `tokenMint.audience` | who opens pages with these tokens; ask the user when the code does not say | `customers`, `staff` or `unknown` |
| `baseUrl` | `window.dbn.baseUrl`, `window.dbn = {...}`, or a `base-url` attribute | the value, or `null` when the app sets none |
| `loaderOrigin` | the self-hosted install that serves the classic script or ES module | the HTTP(S) origin, including any port. Omit when unknown. |
| `csp.present` | enforced `Content-Security-Policy` headers (server, proxy, middleware, `next.config`, `helmet`) and `<meta http-equiv>` | `true` / `false`. Report-only headers do not count. |
| `csp.defaultSrc`, `csp.connectSrc`, `csp.scriptSrc` | the sources of those directives; leave a directive out when the policy does not set it | list of sources as written |
| `csp.scriptSrcElem` | the enforced `script-src-elem` sources that apply to the loader | list of sources as written, including `[]` for a directive with no sources. Omit only when the directive is absent. Pass `null` when you cannot determine the effective script policy or represent it as one list, for example with multiple enforced policies. |

## What the audit compares

- **Plugin (DBN-AUD-301, 302):** cloud accounts should load an exact, current plugin
  (the fix plan offers an edit once the caller verifies the release through the app's source).
  A range (`^`, `~`), a tag (`latest`, `next`) or a URL without a version can change under the end users without a test. A self-hosted server keeps
  the plugin line its release names: never move it to 0.17.x before the server supports it.
  The Cloud loader uses `cdn.usedatabrain.com`. Self-hosted releases that include the loader
  serve it from the install. Keep the exact package or bundle version until your release includes the loader.
- **Token (DBN-AUD-303, 304):** on customer pages the client id comes from the server
  session, never from the browser, and `isAllClient` is not used (it is for internal staff
  pages). The audit flags these only when `audience` is `customers`.
  A guest token with no expiry (`expireAt: null`) is by design for accounts that store tokens:
  that is not a finding.
- **Region (DBN-AUD-309):** the app must call this account's API: set `window.dbn.baseUrl`
  to it before the plugin loads when it is not `https://api.usedatabrain.com`, and never point
  it at another origin. On the hosted MCP connector the region and CSP checks do not run.
- **CSP (DBN-AUD-310).** The effective `connect-src` must allow the API and, for a self-hosted
  loader, the install's runtime index request. It falls back to `default-src` when absent.
  The loader script uses `script-src-elem`, then `script-src`, then `default-src` when the earlier
  directives are absent. Check the actual blocked URL and directive in the browser before
  adding a source. The Cloud script uses `https://cdn.usedatabrain.com`. A self-hosted script
  uses the install origin supplied as `loaderOrigin`. Keep the app's existing sources.

## Making the edits

Apply the fix plan's `appEdits` on a branch, show the diff, and test in staging. Change only
what a finding asks for. After the deploy, read the repository again, pass the new `hostApp`,
and run `databrain_audit` to see the code gone.
