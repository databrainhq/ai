# Numbers that do not match

Two places show a different number. Take **one number, one day, one filter**, and compare. Most
of the time the first four lines find it.

| # | Compare | What to look for |
|---|---|---|
| 1 | Dates | "Last 30 days" with or without today. A week that starts Sunday or Monday. |
| 2 | Timezone | A total that moves between two days near midnight |
| 3 | Filters | A dashboard filter that applies to one chart and not the other |
| 4 | Which date | Ordered, paid or shipped. Created or closed. |
| 5 | What is counted | Rows or people. `COUNT(*)` or `COUNT(DISTINCT id)`. |
| 6 | Joins | A join that repeats rows, so the same sale counts twice |
| 7 | What is left out | Refunds, tests, cancelled orders, empty values |
| 8 | Row limit | A chart that stops at its limit and adds up only those rows |
| 9 | Freshness | A copy or a prepared table that updates once a day |

## Steps

1. Read both charts: `list_widgets`, then the chart's SQL in the app.
2. Walk the lines above. Change one thing at a time until they agree.
3. Show the user the difference in one sentence: "Sales Overview counts refunds, Finance does not."
4. **Ask which one is right.** That is a business choice, so the user decides.
5. Put the right one in one place: a measure in the
   [semantic model](https://docs.usedatabrain.com/guides/datasources/semantic-models), or the same
   chart on both dashboards.
6. Check it against the database for the same day, and write the meaning on the setup card.
