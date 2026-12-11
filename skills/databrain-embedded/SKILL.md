---
name: databrain-embedded
description: Use when a company shows Databrain to its own customers inside its product and wants to set that up, clean it up, or find what is wrong. For requests like "embed Databrain in our app", "our embed is a mess", "a customer sees the wrong data", "the dashboard is blank for some customers", "a filter is missing values", "the PDF is refused", or "can we upgrade the plugin".
---

# Databrain inside your product

Take a company from where it is today to an embed that works for every one of its customers.
Works for a first setup and for a live setup that needs repair.

In this skill a **client** is one of the user's customers, and a **viewer** is a person at a
client who opens the dashboard.

## The promises

- **Learn first.** Companies keep clients apart in different ways, and several are right. Find
  out which one this company uses, and repair it as that. Moving to another way is the user's
  idea, never yours.
- **What works today keeps working.** Test in staging first. Keep the old version until the new
  one is checked.
- **One change, one yes.** Say what changes and who will notice, then wait for the user's own
  yes to that change.
- **Say what you could not check.** An unread source is "not checked", never "fine".

## What you need

| Needs | When it is missing |
|---|---|
| The Databrain connection (`whoami` answers) | Give the install line for the user's AI app from the [README](../../README.md#install). Until it is connected, step 2 is [check by hand](references/check-by-hand.md) and reading the app code. |
| The code of the user's app | Ask for three things: the line that loads the plugin, the server code that makes the guest token, and where the API address is set. Without them, say the app was not checked. |

## 1. Learn the setup

Read first, so you ask less: `DATABRAIN.md` in the app's repository if it is there, then
`whoami`, `list_data_apps`, `list_embeds`, `list_workspaces`, and the app code.

Then ask only what is still unknown, one plain question at a time. "I don't know" is a good
answer: find it in the code and show it.

1. What is going wrong, or what do you want to show first?
2. How does Databrain know which client a viewer belongs to?
3. One dashboard for all clients, or a copy for each client?
4. Databrain cloud (which region), or your own server?
5. Can viewers change dashboards or build charts?
6. Where can we test, and which two clients can we test with?

Where an answer and the code differ, show both: the card says what the code does. Write it back as a
setup card and ask if it is right before going on:

```
Your setup
- Clients are kept apart by: a filter your server puts in each token
- Dashboards: one for all clients
- Plugin: 0.16.84 in the lockfile, range ^0.16.70 in package.json
- Databrain: cloud
- Viewers can: filter and download
- Test place: staging, with two test clients
```

## 2. Check

- **The user named a problem?** Start with its row in [problems](references/problems.md).
- **Always:** find the card's way of keeping clients apart in
  [keep clients apart](references/keep-clients-apart.md), and do that row's check.
- **Nothing live yet?** Follow [setup-databrain](../setup-databrain/SKILL.md) with usage
  `embedded`, then go to step 5.
- **Live already?** Run the platform check as [audit-databrain](../audit-databrain/SKILL.md)
  says, with the app code facts.

Read each finding next to the setup card. Some ask for a client id where the company uses a
filter (DBN-AUD-108, 304). Then check that every page really sends the filter, name the risk if
one does not, and offer the client id as an extra.

## 3. Report

Worst first: wrong data, then errors, then things that will break later, then tidying. Show the
top five and count the rest. Each one says what viewers see, why, and the fix. End with one line
on what was not checked.

Bad: "DBN-AUD-302 `pluginVersionSpec` is not pinned, severity breaks_later."

Good: "**The dashboard code in your app can change by itself.** Your customers could get a new
version before you test it. Fix: one line in `package.json`. Nothing they see today changes.
(DBN-AUD-302)"

**A client can see another client's rows, or the code says they might?** Put it first, and say
which it is: seen, or likely from the code. Give the test that settles it. Offer to take that chart
or page down until then, and give support@usedatabrain.com. The user decides.

## 4. Fix, one at a time

| The fix is about | Do it with |
|---|---|
| A Databrain setting the platform check found | The fix plan in [audit-databrain](../audit-databrain/SKILL.md): preview, yes, apply, undo |
| A new dashboard on a page, or the token code | [embed-dashboard](../embed-dashboard/SKILL.md) |
| Colours, fonts, hidden buttons | [embed-appearance](../embed-appearance/SKILL.md) |
| The plugin version | [move to a newer plugin](references/newer-plugin.md) |
| A new chart or dashboard | [author-dashboard](../author-dashboard/SKILL.md) |
| Something only the Databrain app can change | Say which page, what to click, and link the docs |

App code goes on a branch, with the diff shown. After each fix, check that one thing again
before starting the next.

## 5. Prove it

Check in staging, as two viewers from two different clients:

1. Both open the same page. Each sees only their own rows.
2. A signed-in person with no client set gets no data.
3. Use what viewers use: a filter, a click into a chart, a download, a scheduled report.
4. Does the token have an end (`expireAt` is not null)? Leave the page open past it. It still loads.

Run the platform check again, then finish with three short lists: **fixed**, **kept as it is on
purpose**, and **not checked**.

Offer to save the setup card and those lists as `DATABRAIN.md` in the app's repository, so the
next person or AI app starts from it. Keep keys, tokens, client names and data out of that file.
