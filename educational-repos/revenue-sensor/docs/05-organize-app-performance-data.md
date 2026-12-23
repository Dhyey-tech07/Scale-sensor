# How to organize app performance data in one weekly sheet

**By the end you will have one weekly sheet with a small set of agreed metrics, one row per week per app and store, and a 10-minute routine for reading it every Monday.**

**Time:** 12 min to read, 20 min to set up · **Level:** Beginner · **You need:** the [weekly app metrics template](../templates/weekly-app-metrics.csv), your combined revenue sheet from [tutorial 02](02-track-mobile-app-revenue.md), weekly ad spend · **Last reviewed:** December 2026

## What you will build

- One sheet with 13 columns that covers installs, revenue, refunds, ad spend and profit
- A definitions page your team agreed on once, so nobody argues about numbers again
- Formulas for profit, ROAS and CPI that fill themselves in
- A 10-minute Monday reading routine that ends with one or two actions

```mermaid
flowchart LR
    A["Metric definitions<br/>(agreed once)"] --> B["Weekly sheet<br/>one row per week,<br/>app and store"]
    C["Combined revenue<br/>and ad spend"] --> B
    B --> D["10-minute read<br/>every Monday"]
    D --> E["1 or 2 actions<br/>in notes"]
```

## Step 1: Agree on the definitions once

Before you fill a single cell, open the [metric definitions template](../templates/metric-definitions.md) and agree on each metric with the people who will read the sheet. The point is to have this conversation once, not every week.

Decide at least:

- **Revenue basis:** customer paid, after tax or payout ([tutorial 01](01-the-three-revenue-numbers.md)). This tutorial uses payout.
- **Currency:** one reporting currency, converted per day.
- **Week:** which day a week starts on (Monday is common) and which time zone you use.
- **Installs source:** store installs or installs credited to ads.

> [!IMPORTANT]
> Once a definition is agreed, change it only on purpose, write the date of the change in the definitions file, and recalculate past weeks. A silent change makes every week-on-week comparison wrong.

**Done when:** the definitions file is filled in and shared with everyone who reads the sheet.

## Step 2: Set up the sheet with the template columns

Copy the [weekly app metrics template](../templates/weekly-app-metrics.csv) into Google Sheets, Excel or Numbers. It has these columns:

| Col | Column | What goes in it | Example |
|---|---|---|---|
| A | `week_start` | First day of the week, `YYYY-MM-DD` | 2026-11-02 |
| B | `app` | App name | Example App |
| C | `store` | `apple`, `google` or `all` | apple |
| D | `installs` | Installs in the week, from your agreed source | 2,400 |
| E | `paying_users` | Users who paid at least once in the week | 310 |
| F | `customer_paid` | Money customers paid, refunds subtracted | 6,200.00 |
| G | `payout` | Payout, refunds subtracted | 4,340.00 |
| H | `refunds` | Money refunded in the week, payout basis, as a positive number | 120.00 |
| I | `ad_spend` | Ad spend for this app in the week | 2,500.00 |
| J | `profit` | Formula | |
| K | `roas` | Formula | |
| L | `cpi` | Formula | |
| M | `notes` | What happened and what you will do | New campaign started |

Keep `customer_paid` even if your basis is payout. The gap between the two shows how much tax and commission you pay, and it moves when your country mix changes.

**Done when:** the header row is in place and the definitions file explains every column.

## Step 3: Add the formulas

Put these in row 2 and fill down. They leave a cell empty instead of dividing by zero.

```text
J2 (profit) = G2 - I2
K2 (roas)   = IF(I2=0, "", G2/I2)
L2 (cpi)    = IF(D2=0, "", I2/D2)
```

Format `roas` as a percentage or a ratio, but pick one. If `installs` means all store installs, `cpi` is a blended CPI; write that in the definitions file.

**Done when:** profit, ROAS and CPI calculate on their own when you enter a week.

## Step 4: Fill one row per week, per app, per store

Every Monday, add one row for each app and store for the week that just ended. Take revenue and refunds from your combined sheet, ad spend from your ad exports, installs from your agreed source.

If you only want one row per app, set `store` to `all` and add both stores together. Do not mix the two styles in one sheet.

> [!TIP]
> Write "estimate" in `notes` until the month is closed on final reports (Apple financial reports and Google's earnings report). At month end, update those rows and remove the word. Then everyone knows which weeks are final.

**Done when:** last week has one row per app and store, and nothing else changed.

## Step 5: Read it in 10 minutes

Use the same order every week. A fixed order is what makes it fast.

| Minutes | Look at | Question |
|---|---|---|
| 1 to 2 | `payout` and `profit` vs last week | Did we make more or less than last week? |
| 3 to 4 | `ad_spend` and `roas` | Did spend change, and did revenue follow? |
| 5 to 6 | `installs` and `cpi` | Are new users getting cheaper or more expensive? |
| 7 to 8 | `refunds` as a share of `payout` | Did refunds jump? |
| 9 to 10 | `notes` | What explains it, and what will we do? |

Finish by writing one or two actions in `notes`. A week with no action is fine. A week with seven actions usually means none get done.

**Done when:** the week's row has a note with an explanation and at most two actions.

## Step 6: Keep the history clean

- Never overwrite a past week except when replacing estimates with final figures.
- Never delete a row with a bad week. Bad weeks are information.
- Once a quarter, check the definitions file still matches how the sheet is filled.

> [!WARNING]
> A week with missing data is not a week with zero revenue. If a report has not arrived, leave the cell empty and say so in `notes`. A zero will pull your averages down and trigger false alarms.

**Done when:** your sheet has a continuous run of weeks with no zeros standing in for missing data.

## Worked example

Two weeks of Example App, USD, payout basis. All numbers are invented.

| week_start | store | installs | payout | refunds | ad_spend | profit | roas | cpi |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| 2026-11-02 | apple | 2,400 | 4,340 | 120 | 2,500 | 1,840 | 1.74 | 1.04 |
| 2026-11-02 | google | 3,100 | 3,080 | 90 | 2,000 | 1,080 | 1.54 | 0.65 |
| 2026-11-09 | apple | 2,600 | 4,620 | 310 | 3,200 | 1,420 | 1.44 | 1.23 |
| 2026-11-09 | google | 3,000 | 3,010 | 85 | 2,000 | 1,010 | 1.51 | 0.67 |

The math for Apple, week of 2026-11-09: profit = 4,620 - 3,200 = 1,420. ROAS = 4,620 / 3,200 = 1.44. CPI = 3,200 / 2,600 = 1.23.

The 10-minute read for 2026-11-09:

1. **Profit:** total fell from 1,840 + 1,080 = 2,920 to 1,420 + 1,010 = 2,430.
2. **Spend and ROAS:** Apple spend rose 28% (3,200 / 2,500 = 1.28), but Apple payout rose only 6.5% (4,620 / 4,340 = 1.065). ROAS dropped from 1.74 to 1.44.
3. **Installs and CPI:** Apple CPI rose from 1.04 to 1.23. The extra spend bought expensive installs.
4. **Refunds:** Apple refunds went from 120 to 310, from 2.8% of payout (120 / 4,340) to 6.7% (310 / 4,620).
5. **Notes:** "New Apple campaign started 2026-11-09. Action 1: check refund reasons for that campaign's users. Action 2: hold its budget until day 7 cohort ROAS is in."

Google was steady, so it needs no action.

## Try it yourself

Add this row for the week of 2026-11-16: store `apple`, installs 2,000, payout 3,900, refunds 100, ad spend 1,500. Calculate profit, ROAS and CPI, and write the one thing you would look at next.

<details>
<summary><strong>Show the answer</strong></summary>

- Profit: 3,900 - 1,500 = **2,400**
- ROAS: 3,900 / 1,500 = **2.60**
- CPI: 1,500 / 2,000 = **0.75**

Profit is up (from 1,420), because spend was cut by more than half (1,500 vs 3,200). But installs fell 23% (2,000 / 2,600 = 0.77). The thing to look at next: whether fewer new users this week means fewer renewals in the weeks to come. Check the cohort numbers ([tutorial 04](04-calculate-app-advertising-profitability.md)) before celebrating.

Refunds are back down: 100 / 3,900 = 2.6% of payout.

</details>

## Common mistakes

- **Too many metrics.** Fix: keep the 13 columns. Add a metric only if someone will act on it.
- **Changing a definition without telling anyone.** Fix: date every change in the definitions file and recalculate past weeks.
- **Mixing `all` rows with per-store rows.** Fix: pick one style per sheet.
- **Typing profit and ROAS by hand.** Fix: use formulas so they always match the inputs.
- **Reading without writing an action.** Fix: end every read with a note.

## Checklist

- [ ] Definitions are agreed and written in the definitions file
- [ ] The sheet uses the template's 13 columns
- [ ] Profit, ROAS and CPI are formulas
- [ ] One row per week, per app, per store (or per app with `all`)
- [ ] Estimated weeks are marked until the month is closed
- [ ] Every week has a note with at most two actions

## Official sources

- Apple: [Download and view Sales and Trends reports](https://developer.apple.com/help/app-store-connect/view-sales-and-trends/download-and-view-reports/)
- Apple: [Financial report fields](https://developer.apple.com/help/app-store-connect/reference/reporting/financial-report-fields/)
- Google: [Download and export monthly reports](https://support.google.com/googleplay/android-developer/answer/6135870)
- Google: [Download sales and payout reports](https://support.google.com/googleplay/android-developer/answer/2482017)

---

[← Previous: How to calculate app advertising profitability](04-calculate-app-advertising-profitability.md) · [All tutorials](README.md)

<sub>Want this done automatically? Revenue Sensor connects App Store Connect, Google Play and your ad networks and shows real profit and true ROAS for every app, one net figure after commission, tax and refunds, per app, country and day. [Start free](https://revenuesensor.com/?utm_source=github&utm_medium=docs&utm_campaign=revenue-sensor-tutorials), no credit card required.</sub>
