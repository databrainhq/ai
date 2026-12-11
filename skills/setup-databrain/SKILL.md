---
name: setup-databrain
description: Use when someone starts with Databrain or asks "how should we set up Databrain", "set up embedding for our app", "is our setup the way Databrain wants it", or "bring our setup up to the right shape". Interviews in plain questions, gives the recommended blueprint from the Databrain rulebook, builds it step by step with the user's approval at each write (new users) or compares and fixes (existing users), and ends with a clean audit.
---

# Set up Databrain the way it is meant to be used

The one source of truth is the rulebook resource `databrain://rulebook`: principles (BP) say what a
good setup is and what problem each prevents; checks (DBN-AUD) find where a live setup
differs. Read it before you explain anything; never invent a rule.

## The rules you never break

- Nothing that works for the user's own customers today may break.
- You never approve a write on the user's behalf. Before each write, show its plain-words
  summary and wait for their own explicit yes. Some clients also show their own Allow
  dialog; that depends on the client and never replaces the user's yes.
- The client id of a guest token comes from the user's server session, never from the browser.
- Mint guest tokens without `expiryTime` and pass the returned `expireAt` to the page, which gets
  the next token before it. `expireAt: null` means the token does not expire, by design for accounts
  that store tokens: do not add a short `expiryTime` to "fix" that.

## 1. Interview

Ask in plain words, one question at a time, and accept "I don't know":

1. Is it for your own team, for your customers inside your app, or both?
2. How is client data kept apart: one database per client, shared tables with a client
   column, or not at all?
3. Which framework is your app (React, Next.js, Vue, Angular, Svelte, Solid, plain HTML)?
4. Databrain cloud, or your own Databrain server? Which API address do you use?
5. Should your customers build their own charts?
6. Do you have a staging environment?
7. Who in your team may edit dashboards, and who only views?

## 2. Blueprint

Call `databrain_blueprint` with the answers (`existingSetup: true` for a company that already
uses Databrain). Ask every `askFirst` question before going on. Explain each principle it lists
in one or two plain sentences, with the ticket it prevents.

## 3a. New user: build it

Walk `steps` in order with the tool each one names. Use the real names from the user's data, never
the placeholders. Show the step's `summary` before each write. `create_datamart` dry-runs first and
applies only after the user types the confirmation it asks for. For the app: pin the exact plugin
version, set the API address when the blueprint gives one, add the token route on their server,
the component from the blueprint `code` (it fetches the token from that route and sends no
tenant field), and the CSP; edit on a branch and show the diff. If the blueprint answers
`blocked`, ask its questions first and build nothing.

## 3b. Existing user: compare and fix

Read their app repository into `hostApp` facts (see the audit-databrain skill), run
`databrain_audit`, explain the differences from the blueprint worst first, and walk
`databrain_fix_plan` with their approval at each step.

## 4. Finish

Run `databrain_audit` with the app facts until it is clean: no finding above info, every
source read, and nothing in `notChecked` that the user can give facts for. List the info findings. Name any source that could not be read; the
audit says nothing about it. List each `notAvailableYet` code as a check that did not run yet,
and call the result clean only for the checks that ran.
