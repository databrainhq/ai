---
name: databrain-internal
description: Use when a company's own team works in Databrain and wants to set it up, clean it up, or find what is wrong. For requests like "set up Databrain for our team", "our dashboards are a mess", "two charts show different numbers", "our weekly report stopped", "a chart shows an error", "I cannot see a dashboard", or "who can edit what".
---

# Databrain for your own team

Take a team from where it is today to dashboards people find, numbers people trust, and reports
that arrive. Works for a first setup and for a workspace that has grown messy.

Dashboards that the company's customers see inside its product follow
[databrain-embedded](../databrain-embedded/SKILL.md).

## The promises

- **Learn first.** Ask how the team works before suggesting a new shape.
- **Check who uses it before changing it.** A dashboard that looks unused can be in an email, or on
  a customer's page.
- **One change, one yes.** Say what changes and who will notice, then wait for the user's own yes.
- **Say what you could not check.** An unread source is "not checked", never "fine".

## What you need

The Databrain connection: `whoami` answers. Without it, give the install line for
the user's AI app from the [README](../../README.md#install). Until it is connected, walk the user
through the app with [problems](references/problems.md), and say what was not checked.

## 1. Learn the setup

Read first, so you ask less: `DATABRAIN.md` if the user has one, then `whoami`,
`list_datasources`, `list_datamarts`, `list_workspaces`, and `list_dashboards`. Call
`list_data_apps` and `list_embeds` too: a dashboard that has an embed can be on a customer's page.

Then ask only what is still unknown, one plain question at a time:

1. What is going wrong, or what do you want to see first?
2. Which three numbers must always be right?
3. Who builds dashboards, and who only looks?
4. Who gets a report by email, and how often?

Write it back as a setup card and ask if it is right before going on:

```
Your setup
- Data: one Postgres database, synced
- Numbers that matter: revenue, active accounts, open tickets
- Builders: 3 people. Viewers: 20.
- Dashboards: 14 in 3 workspaces, 2 of them on customer pages
- Reports: weekly sales, Monday 9:00, to 6 people
```

## 2. Check

- **The user named a problem?** Start with its row in [problems](references/problems.md).
- **Two numbers disagree?** Go to [numbers that do not match](references/numbers-do-not-match.md).
- **Nothing set up yet?** Follow [setup-databrain](../setup-databrain/SKILL.md) with usage
  `internal`, then go to step 5.
- **A full clean-up?** Run the platform check as [audit-databrain](../audit-databrain/SKILL.md)
  says, for the areas `data`, `metrics_dashboards`, `reports_exports` and `access`. Then make the
  list below.

### The clean-up list

Sort every dashboard into one of four groups, and let the user move lines between groups:

| Group | How to tell |
|---|---|
| **Keep** | It shows a number on the setup card, goes out by email, or is on a customer's page |
| **Fix** | It is used, and a chart fails or a number is wrong |
| **Join** | Two show the same thing. Keep the one with the right number, and move the missing charts over. |
| **Ask** | No one knows who it is for. Ask its owner, and keep it until they answer. |

The Databrain connection cannot see email schedules for the team, and it cannot delete a
dashboard. Ask the user to read the **Report scheduler** menu on each dashboard, and to delete in
the app, after the replacement is live.

## 3. Report

Worst first: wrong numbers, then errors, then reports that do not arrive, then tidying. Show the
top five and count the rest. Each one says what people see, why, and the fix. End with one line on
what was not checked.

Bad: "DBN-AUD-110 query errors on 3 externalMetrics."

Good: "**Three charts on Sales Overview show an error.** The table they read was renamed. Fix:
point them at the new name. (DBN-AUD-110)"

## 4. Fix, one at a time

| The fix is about | Do it with |
|---|---|
| A setting the platform check found | The fix plan in [audit-databrain](../audit-databrain/SKILL.md): preview, yes, apply, undo |
| A new dashboard or chart | [author-dashboard](../author-dashboard/SKILL.md) |
| How charts look | [style-dashboard](../style-dashboard/SKILL.md) |
| New tables or columns that do not show | `sync_datasource` |
| A number that people define differently | One measure in the [semantic model](https://docs.usedatabrain.com/guides/datasources/semantic-models), used by every chart |
| People, roles, email, deleting | The Databrain app: say which page, what to click, and link the docs |

After each fix, check that one thing again before starting the next.

## 5. Prove it

1. Each number on the setup card matches the database, for one day the user knows.
2. Every dashboard in **Keep** and **Fix** opens with no error.
3. A viewer signs in and finds the main dashboard without help.
4. One test report arrives.

Run the platform check again, then finish with three short lists: **fixed**, **kept as it is on
purpose**, and **not checked**.

Offer to save the setup card and those lists as `DATABRAIN.md` where the team keeps its docs, so the
next person or AI app starts from it. Keep passwords, keys and customer data out of that file.
