# How to understand Google Play Console financial data

**By the end you will know when to use Google's estimated sales report and when to use the earnings report, how charges, Google fees, taxes and refunds appear as rows, and how to match a month of earnings to your payout.**

**Time:** 15 min · **Level:** Intermediate · **You need:** a Play Console account with the "View financial data" permission, a spreadsheet with pivot tables · **Last reviewed:** December 2026

## What you will learn

- The difference between the estimated sales report and the earnings report, and which one to trust for what
- How one order turns into several rows in the earnings report
- How to total charges, fees and refunds with one pivot table
- How to match a month's earnings to the payout in your bank

```mermaid
flowchart LR
    A["Customer order"] --> B["Estimated sales report<br/>(daily, UTC,<br/>buyer currency)"]
    A --> C["Earnings report<br/>(monthly, your<br/>payout currency)"]
    B --> D["Trends"]
    C --> E["Accounting and<br/>payout matching"]
```

## Step 1: Open the financial reports

In Play Console, open the downloadable reports area and choose the financial reports. You need the "View financial data" permission. If you cannot see financial reports, ask your account owner to grant it.

You will see two reports that matter for revenue:

- the **estimated sales report**, one file per month, updated daily
- the **earnings report**, generated once per month for the previous month

**Done when:** you have downloaded last month's estimated sales file and last month's earnings file.

## Step 2: Know which report answers which question

| | Estimated sales report | Earnings report |
|---|---|---|
| **Updated** | Daily, recent charges and refunds added to the current month's file | Once a month, typically available by the fifth of the following month |
| **One row is** | One order | One transaction line (a charge, a fee, a tax line, a refund) |
| **Amounts** | What the buyer paid, in the buyer's currency | Converted to the currency you are paid in |
| **Google's fees** | Not deducted | Shown as their own rows |
| **Date column** | `Order Charged Date`, UTC | `Transaction Date`, Pacific Time |
| **Use it for** | Trends, daily checks, pricing tests | Accounting, P&L, payout matching |

Google itself says the estimated sales report is not recommended for accounting. It also lacks withholding tax and chargeback adjustments.

> [!IMPORTANT]
> The two reports use different dates. Google's help page describes the estimated report's `Order Charged Date` in UTC and the earnings report's `Transaction Date` in Pacific Time. Orders near midnight can land on different days, so the two never match exactly day by day.

**Done when:** you can say, for any question, which of the two files to open.

## Step 3: Read the estimated sales report

Each row is one order. The columns you need most:

| Column | What it tells you |
|---|---|
| `Order Number` | The order ID (for example `GPA.0000-0000-0000-00001`) |
| `Order Charged Date` | The date in UTC |
| `Financial Status` | Whether the order was charged or refunded |
| `Product Type` | App, in-app product or subscription |
| `Currency of Sale` | The buyer's currency |
| `Item Price` | The price before tax, in the buyer's currency |
| `Taxes Collected` | Tax on the order, in the buyer's currency |
| `Charged Amount` | Item price plus taxes collected |
| `Country of Buyer` | The buyer's country |

Two cautions. Amounts use a comma as the thousands separator, so check your spreadsheet reads "1,299.00" as a number. And the file is in many currencies, so convert each row before you add anything (see [tutorial 02](02-track-mobile-app-revenue.md)).

**Done when:** you can filter last month's file to refunded orders and count them.

## Step 4: Read the earnings report, one order at a time

In the earnings report, one customer order becomes several rows. The `Transaction Type` column says what each row is. Google lists these types: Charge, Google fee, Tax, Charge refund, Google fee refund, Charge rebill, Tax rebill, Google fee rebill, and Adjustment.

| Transaction Type | Meaning | Sign |
|---|---|---|
| Charge | The sale | positive |
| Google fee | Google's service fee on that sale | negative |
| Tax | A tax line on the sale | depends on the line |
| Charge refund | The sale reversed | negative |
| Google fee refund | The fee given back on a refund | positive |
| Rebill types | A charge, tax or fee charged again | as the original |
| Adjustment | A correction | either |

The amount you care about is `Amount (Merchant Currency)`: the line's amount after conversion to the currency you are paid in. The `Merchant Currency` column names that currency. `Service Fee %` shows the fee rate applied.

> [!NOTE]
> Tax rows are part of the report total, so include them when you match the payout. Keep them out of revenue. Tax is never your income, whichever basis you use.

**Done when:** you can pick one order number and explain every row that carries it.

## Step 5: Total the report with one pivot table

Build a pivot: rows = `Transaction Type`, values = sum of `Amount (Merchant Currency)`. Then calculate, as Google's own help suggests:

```text
Transaction value = Charge + Charge refund
Google fees       = Google fee + Google fee refund
Fee percentage    = Google fees / Transaction value
Net earnings      = sum of every row in the report
```

Net earnings is the figure that goes into your P&L as payout for Google Play. It is the number the [app P&L template](../templates/app-pnl-template.csv) expects.

**Done when:** your pivot shows each transaction type and a grand total.

## Step 6: Use the earnings report for accounting

Close each month on the earnings report, not on the estimated report. When it arrives, replace the month's estimated Google rows in your combined sheet with the earnings figures. If the two differ by a few percent, that is normal: the estimate had no fees, no withholding, no adjustments and used a different date.

> [!WARNING]
> The earnings report can include a transaction timestamp in the following month, because Google generates reports by issue timestamp. Do not delete those rows as "wrong month". Keep them, and note them in your month-end notes.

**Done when:** last month's Google revenue in your books comes only from the earnings report.

## Step 7: Match the earnings to your payout

Google says the payout arrives several weeks after the earnings report becomes available. To match it:

1. Take the grand total of `Amount (Merchant Currency)` for the month. That is what you expect.
2. Find the matching payout in Play Console's payments area and in your bank.
3. Explain each difference: withholding tax, bank or intermediary fees, adjustment rows, and conversion if your bank account is in another currency.
4. Write the explanation in the [month-end checklist](../templates/month-end-checklist.md).

**Done when:** the expected total and the bank deposit are equal, or every difference has a written reason.

## Worked example

Example Studio's earnings report for Example App, in USD (all IDs and amounts invented; your fee rate is in the `Service Fee %` column and on Google's fee pages):

| Order | Transaction Type | Amount (Merchant Currency) |
|---|---|---:|
| GPA.0000-0000-0000-00001 | Charge | 9.99 |
| GPA.0000-0000-0000-00001 | Google fee | -1.50 |
| GPA.0000-0000-0000-00002 | Charge | 9.99 |
| GPA.0000-0000-0000-00002 | Google fee | -1.50 |
| GPA.0000-0000-0000-00003 | Charge | 4.99 |
| GPA.0000-0000-0000-00003 | Google fee | -0.75 |
| GPA.0000-0000-0000-00001 | Charge refund | -9.99 |
| GPA.0000-0000-0000-00001 | Google fee refund | 1.50 |

The pivot:

| Transaction Type | Sum |
|---|---:|
| Charge | 9.99 + 9.99 + 4.99 = 24.97 |
| Charge refund | -9.99 |
| Google fee | -1.50 - 1.50 - 0.75 = -3.75 |
| Google fee refund | 1.50 |
| **Grand total** | **12.73** |

Transaction value = 24.97 - 9.99 = 14.98. Google fees = -3.75 + 1.50 = -2.25. Fee percentage = 2.25 / 14.98 = 15.0%. Net earnings = 14.98 - 2.25 = 12.73, which equals the grand total. Order 00001 was fully refunded, so its four rows add up to zero.

## Try it yourself

An earnings report has three Charge rows of 19.99, three Google fee rows of -3.00, one Charge refund of -19.99 and one Google fee refund of 3.00. What are the transaction value, the Google fees and the net earnings?

<details>
<summary><strong>Show the answer</strong></summary>

- Charges: 3 x 19.99 = 59.97
- Transaction value: 59.97 - 19.99 = **39.98**
- Google fees: 3 x -3.00 + 3.00 = **-6.00**
- Net earnings: 39.98 - 6.00 = **33.98**

Check by adding every row: 59.97 - 9.00 - 19.99 + 3.00 = 33.98.

</details>

## Common mistakes

- **Closing the month on the estimated sales report.** Fix: wait for the earnings report.
- **Summing only Charge rows.** Fix: include every transaction type; the grand total is net earnings.
- **Adding `Charged Amount` across currencies.** Fix: convert each row first, or use the earnings report, which is already converted.
- **Expecting the two reports to match by day.** Fix: they use different time zones. Compare months.
- **Counting tax as revenue.** Fix: include tax rows when matching payout, exclude them from revenue.

## Checklist

- [ ] I have the "View financial data" permission
- [ ] I use the estimated sales report for trends only
- [ ] I close each month on the earnings report
- [ ] My pivot shows every transaction type and a grand total
- [ ] I know which currency my earnings report is in
- [ ] Every payout difference has a written reason

## Official sources

- Google: [Download and export monthly reports](https://support.google.com/googleplay/android-developer/answer/6135870)
- Google: [Download sales and payout reports](https://support.google.com/googleplay/android-developer/answer/2482017)
- Google: [Service fees](https://support.google.com/googleplay/android-developer/answer/112622)
- Google: [Understanding Google Play's lower service fees](https://support.google.com/googleplay/android-developer/answer/16954621)

---

[← Previous: How to track mobile app revenue across both stores](02-track-mobile-app-revenue.md) · [All tutorials](README.md) · [Next: How to calculate app advertising profitability →](04-calculate-app-advertising-profitability.md)

<sub>Want this done automatically? Revenue Sensor connects App Store Connect, Google Play and your ad networks and shows real profit and true ROAS for every app, one net figure after commission, tax and refunds, per app, country and day. [Start free](https://revenuesensor.com/?utm_source=github&utm_medium=docs&utm_campaign=revenue-sensor-tutorials), no credit card required.</sub>
