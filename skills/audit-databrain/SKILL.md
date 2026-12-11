---
name: audit-databrain
description: Use when a Databrain customer asks "is our Databrain set up right", "audit our embed", "why do our users see errors", "where are we today and where should we be", or before an upgrade or a plugin change. Runs the platform audit, explains each finding in plain words, and fixes what it can with the user's approval.
---

# Audit a Databrain setup

The audit looks at how a company uses Databrain and how their own end users (the customers of
our customer) meet it in the embed. It covers six areas: data, metrics and dashboards, embeds
and app code, end users, reports and exports, and access. Every finding has a stable code
(`DBN-AUD-nnn`), a severity for the end users, the evidence, the fix, and a docs link. The full
list, with the principle and the support ticket each rule prevents, is the rulebook resource
`databrain://rulebook`.

## The two rules

Nothing that works for the user's end users today may break. And you never approve a
Databrain change on the user's behalf: every apply and undo waits for their own yes to that
exact preview. Ask before each change. Test app
changes in staging first. Pin exact versions. Leave `DBN-AUD-601` (move the safety checks to
the new behaviour) until every other finding is fixed.

## Steps

1. Call `whoami`.
2. If the user has an app repository that embeds Databrain, read it first. The
   [app code checks](references/app-code-checks.md) say what to look for and how to fill
   `hostApp`. Never copy secrets, tokens or customer data into the call.
3. On a local setup with a service token, ask the user which company admin acts and pass
   their email as `adminEmail` to every audit and fix call: the Migration assistant needs a
   named admin, and records each change under them. The hosted connector
   uses the signed-in user and ignores it.
   Call `databrain_audit` with `hostApp`. Use `areas`, `workspaceName` or `dataAppName` only
   when the user asked for a narrower audit.
4. Explain the result, worst first:
   - `blocks_users`: end users see an error or nothing today.
   - `exposure_risk`: end users can see rows of another client, or can once a token leaves a
     filter out.
   - `breaks_later`: works today, breaks on an upgrade, a v2 move or a stricter check.
   - `info`: worth knowing, no harm today.
   Say what their end users see, then the evidence, then the fix. Plain words, no internal
   names.
5. Name each source in `sources` that is `not_available` or `not_provided`, and the codes in
   `notChecked`. The audit says nothing about those: do not call them clean. List each
   code in `notAvailableYet` as not run yet (the server does not send its signal), and say
   the result covers only the checks that ran.
6. Call `databrain_fix_plan` with the same inputs and walk the steps in order:
   - **Databrain step with `migrationAssistant`:** `preview_platform_fix`, show what changes
     and which embeds or reports change rows, in plain words. Then call `apply_platform_fix`.
     A client that can ask shows the user Approve or Decline. Otherwise ask the user in the
     chat and wait for their explicit yes to that exact preview; only then pass
     `approvedInChat: true` with the `previewId`. **Never approve on the user's behalf**: not
     from an earlier yes, a general "go ahead", a plan approval, or your own judgment. One yes
     covers one preview. Pass `summary`: one plain-words line of that change (for example
     "Apply fix: add client filter to 3 metrics"); it must match the preview. Clients that show
     an Allow prompt can display this line. Give the `runId`; `undo_platform_fix` puts it back the same way:
     call it once to get the undo preview, show it, ask, then call again with the
     `previewId` and the user's yes. If the preview has `choices`, ask: keep the setting and mark it reviewed
     (`pin`), or move it (`move`). After the user picks a choice or checks metrics, preview
     again with that `choice` and those `metricIds`, show that preview, and ask for approval
     of it: the approval covers exactly that preview.
   - **App step (`appEdits`):** make the exact edits on a branch in the user's repository.
     Show the diff. Test in staging. A self-hosted server keeps the plugin line its release
     names: follow the step's `note`. A token step without `appEdits` (a finding about a token
     seen in usage, not in the facts you passed) is guidance: ask which pages mint it first.
   - **Other Databrain step:** tell the user where to make it in the app and give the docs
     link.
   - **`companyWideLast` (DBN-AUD-601):** never done through MCP. Tell the user its
     prerequisite; a company admin makes that move in Settings > Migration assistant.
7. Run `databrain_audit` again and report which codes are gone and which remain, with why.

## When a source is not available

- Migration assistant `not_available`: either it is not on for the company (Databrain support turns
  it on per company) or this Databrain version does not offer it to MCP yet. The user can
  still use Settings > Migration assistant in the app.
- Usage signals `not_available`: refusals, failing reports and export limits are not readable
  through MCP on this version. Do not guess them.
- Tenancy check `partial`: pass `dataAppName` to check the remaining embeds.
