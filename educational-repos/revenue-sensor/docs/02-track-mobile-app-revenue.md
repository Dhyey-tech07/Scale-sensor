# How to track mobile app revenue across both stores

**By the end you will have a simple daily and weekly routine that turns App Store Connect and Google Play Console reports into one combined sheet, in one currency, on one calendar, with refunds included.**

**Time:** 15 min to read, about 10 min a day after setup · **Level:** Beginner · **You need:** report access in App Store Connect (Sales, Finance or Admin role) and Play Console ("View financial data" permission), a spreadsheet · **Last reviewed:** December 2026

## What you will build

- A combined revenue sheet with one row per store, app, country and day
- Three fixed rules your team agrees on: one revenue basis, one currency, one calendar
- A daily pull (estimates, for trends) and a month-end swap (final reports, for accounting)
- A weekly roll-up that feeds the [weekly app metrics sheet](../templates/weekly-app-metrics.csv)

```mermaid
flowchart LR
    A["Apple<br/>Sales and Trends"] --> C["Combined sheet<br/>one currency,<br/>one calendar"]
    B["Google Play<br/>estimated sales"] --> C
    C --> D["Weekly roll-up"]
    E["Apple financial +<br/>Google earnings"] -->|"month end:<br/>replace estimates"| C
```

## Step 1: Fix your three rules before you pull anything

Write these three rules in your [metric definitions file](../templates/metric-definitions.md). Every later step depends on them.

| Rule | Example choice | Why |
|---|---|---|
| Revenue basis | Payout (see [tutorial 01](01-the-three-revenue-numbers.md)) | Mixing bases is the most common reporting error |
| Reporting currency | USD | Stores report in many currencies; you can only add one |
| Calendar | Each store's own report day, compared weekly | Apple and Google do not use the same time zone |

**Done when:** the three rules are written down and nobody on the team disagrees.

## Step 2: Pull the daily reports from both stores

Each morning, download yesterday's data.

**Apple.** In App Store Connect, open Sales and Trends and download the daily Summary Sales report. Each row is one product in one country on one day, with `Units`, `Customer Price` and `Developer Proceeds` (both per unit) and the currencies.

**Google.** In Play Console, open the downloadable reports area and choose financial reports. The estimated sales report is one file per month, updated daily with recently charged and refunded transactions. Each row is one order, with `Order Charged Date`, `Financial Status`, `Item Price`, `Taxes Collected`, `Charged Amount` and `Currency of Sale`.

> [!IMPORTANT]
> Both daily sources are estimates. Apple Sales and Trends and Google's estimated sales report are for spotting trends. Apple's financial reports and Google's earnings report are for accounting. You will swap them in at month end (Step 7).

Stores publish data with a delay and revise recent days. Re-import the last few days each time instead of only the newest one, and treat a missing day as "not arrived yet", never as zero.

**Done when:** you have yesterday's Apple file and the current month's Google file saved in one folder.

## Step 3: Copy both into one combined sheet

Use one tab with the same columns for both stores. One row per store, app, country, product and day.

| Column | Apple source | Google source |
|---|---|---|
| `date` | Begin Date | Order Charged Date |
| `store` | `apple` | `google` |
| `app` | your app name | your app name |
| `country` | Country Code | Country of Buyer |
| `units` | Units (negative for refunds) | count of orders (negative for refunds) |
| `customer_paid_local` | Units x Customer Price | Charged Amount (negative for refunds) |
| `payout_local` | Units x Developer Proceeds | Item Price x (1 - your fee rate), marked as estimate |
| `currency` | Currency of Proceeds | Currency of Sale |
| `fx_rate` | that day's rate to USD | that day's rate to USD |
| `payout_usd` | payout_local x fx_rate | payout_local x fx_rate |

Google's estimated sales report does not deduct Google's fees, so a daily Google payout figure has to be estimated with your fee rate. Take that rate from the `Service Fee %` column of your latest earnings report, not from memory.

**Done when:** both stores sit in one tab with identical columns.

## Step 4: Convert each row at that day's rate

Convert every row to your reporting currency using the exchange rate **for the row's date**. Then add.

```text
payout_usd = payout_local x fx_rate_on_that_date
```

Two rules: convert row by row (never add yen and euros first), and never use today's rate for last month. If you do, last month's revenue changes every time a currency moves.

**Done when:** every row has a `payout_usd` value and the rate source is written in your definitions file.

## Step 5: Keep one calendar

Apple's downloaded Sales and Trends reports use Pacific Time. Google's estimated sales report uses UTC (`Order Charged Date`). Apple's summary report is already grouped by day, so you cannot shift it hour by hour.

The practical answer for most teams: keep each store's own day, label it, and judge performance on **weeks and months**, where the few hours of difference barely matter. Do not compare one Apple day with one Google day and draw conclusions.

> [!TIP]
> Your ad accounts have their own time zones too. When you add ad spend later, set each ad account's time zone in your notes, and compare ad spend and revenue weekly as well.

**Done when:** your definitions file says which time zone each source uses.

## Step 6: Include refunds, every time

Refunds belong in the sheet as negative rows, not in a separate place you forget.

- **Apple:** refund rows have negative `Units` and negative `Customer Price`. `Units x Developer Proceeds` gives a negative payout.
- **Google estimated sales:** the `Financial Status` column shows which orders were refunded. Enter them with negative amounts.

Then add a simple check column, `is_refund`, so you can count refunds per week.

**Done when:** a filter on `is_refund` shows the week's refunds, and your revenue total is lower because of them.

## Step 7: Roll up weekly, replace estimates monthly

**Weekly (Monday, 10 minutes):** total last week by app and store, and copy the totals into the [weekly app metrics sheet](../templates/weekly-app-metrics.csv). [Tutorial 05](05-organize-app-performance-data.md) shows how to read it.

**Monthly:** when the final reports arrive (Apple financial reports, and Google's earnings report, which is typically available by the fifth of the following month), replace the month's estimated rows with the final figures. Use the [month-end checklist](../templates/month-end-checklist.md) and copy the month into the [app P&L template](../templates/app-pnl-template.csv).

> [!WARNING]
> Never close your books on estimates. The final numbers can differ, and only the final reports carry Google's actual fees, withholding and adjustments.

**Done when:** last month's rows are all from final reports and marked "final".

## Worked example

Example Studio sells a monthly subscription to Example App on both stores in one euro-area country. Reporting currency is USD. The exchange rate on the day is 1 EUR = 1.08 USD (invented). For the Google payout estimate, the team uses the rate from its latest earnings report, invented here as 15%.

| store | units | customer price (EUR) | payout per unit (EUR) | customer_paid_local | payout_local |
|---|---:|---:|---:|---:|---:|
| apple | 80 | 5.99 | 4.28 | 479.20 | 342.40 |
| apple | -2 | 5.99 | 4.28 | -11.98 | -8.56 |
| google | 60 | 5.99 | 5.03 x 0.85 | 359.40 | (see below) |
| google | -1 | 5.99 | 5.03 x 0.85 | -5.99 | (see below) |

Apple payout: 80 x 4.28 = 342.40, minus 2 x 4.28 = 8.56, gives **333.84 EUR**.

Google payout estimate: net orders 60 - 1 = 59. Item price before tax is 5.03. 59 x 5.03 = 296.77. 296.77 x 0.85 = **252.25 EUR** (rounded).

Convert each store, then add:

| store | payout (EUR) | x 1.08 | payout (USD) |
|---|---:|---:|---:|
| apple | 333.84 | 333.84 x 1.08 | 360.55 |
| google | 252.25 | 252.25 x 1.08 | 272.43 |
| **total** | | | **632.98** |

Customer paid for the day, for reference: (479.20 - 11.98 + 359.40 - 5.99) x 1.08 = 820.63 x 1.08 = 886.28 USD. Same day, two correct numbers. The team reports 632.98, because its basis is payout.

## Try it yourself

On one day your Apple payout is 30,000 JPY from sales, and there were 2 refunds with `Developer Proceeds` of 700 JPY each. Your Google payout from the same day is 150.00 USD. The JPY rate on that day is 0.0067 USD (invented). What is the combined payout in USD?

<details>
<summary><strong>Show the answer</strong></summary>

Apple refunds: -2 x 700 = -1,400 JPY.

Apple net payout: 30,000 - 1,400 = 28,600 JPY.

Convert: 28,600 x 0.0067 = 191.62 USD.

Combined: 191.62 + 150.00 = **341.62 USD**.

If you got 351.00, you forgot the refunds (30,000 x 0.0067 = 201.00, plus 150.00).

</details>

## Common mistakes

- **Comparing one Apple day with one Google day.** Fix: they use different time zones. Compare weeks.
- **Converting the monthly total at today's rate.** Fix: convert each row at the rate for its own date.
- **Leaving refunds in a separate tab.** Fix: keep them as negative rows in the same sheet.
- **Treating Google's estimated amounts as payout.** Fix: estimate fees with your own rate, then replace with the earnings report at month end.
- **Filling gaps with zero.** Fix: a missing day means "not arrived". Re-import recent days.

## Checklist

- [ ] Revenue basis, currency and calendar are written in our definitions file
- [ ] Apple and Google data sit in one tab with the same columns
- [ ] Every row is converted at its own day's rate
- [ ] Refunds are negative rows in the same sheet
- [ ] Weekly totals go into the weekly metrics sheet
- [ ] At month end, estimates are replaced by final reports

## Official sources

- Apple: [Download and view Sales and Trends reports](https://developer.apple.com/help/app-store-connect/view-sales-and-trends/download-and-view-reports/)
- Apple: [Summary Sales Report fields](https://developer.apple.com/help/app-store-connect/reference/reporting/summary-sales-report/)
- Apple: [Sales and Trends reports availability](https://developer.apple.com/help/app-store-connect/reference/reporting/sales-and-trends-reports-availability/)
- Apple: [Financial report fields](https://developer.apple.com/help/app-store-connect/reference/reporting/financial-report-fields/)
- Google: [Download and export monthly reports](https://support.google.com/googleplay/android-developer/answer/6135870)
- Google: [Download sales and payout reports](https://support.google.com/googleplay/android-developer/answer/2482017)

---

[← Previous: The three revenue numbers](01-the-three-revenue-numbers.md) · [All tutorials](README.md) · [Next: How to understand Google Play Console financial data →](03-understand-google-play-console-data.md)

<sub>Want this done automatically? Revenue Sensor connects App Store Connect, Google Play and your ad networks and shows real profit and true ROAS for every app, one net figure after commission, tax and refunds, per app, country and day. [Start free](https://revenuesensor.com/?utm_source=github&utm_medium=docs&utm_campaign=revenue-sensor-tutorials), no credit card required.</sub>
