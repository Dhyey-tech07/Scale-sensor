# 03. Reading Google Play financial reports

> [!NOTE]
> **Draft outline.** The full step-by-step tutorial is being written. This page shows exactly what it will cover.

**Time to read:** 10 min · **Level:** Beginner · **Last reviewed:** December 2026

## You will learn

- The difference between the estimated sales report and the earnings report
- Where to download each one in Play Console
- How charges, Google fees, taxes and refunds appear as separate rows
- Which report to use for accounting

## Before you start

- The "View financial data" permission in Play Console
- Access to the app's Google Cloud Storage reports bucket, or to the Download reports page

## Steps this guide will walk through

1. Open Download reports and choose Financial in Play Console
2. Download last month's earnings report and the estimated sales report for the same month
3. Open the earnings report and read the Transaction Type column
4. Add Charge and Google fee rows to see your net for one order
5. Find refund rows and match them to the original order
6. Compare the earnings total with the estimated total and explain the gap

## Worked example

The sample file `sample-data/google-earnings-sample.csv` contains invented orders for com.example.app, with charges, Google fees, one refund and its fee refund.

## Common mistakes

- Closing the month on the estimated sales report
- Counting a Google fee row as a separate sale
- Treating the merchant currency amount as the buyer's price

## Official sources

- Google: [Download and export monthly reports](https://support.google.com/googleplay/android-developer/answer/6135870)
- Google: [Download sales and payout reports](https://support.google.com/googleplay/android-developer/answer/2482017)

---

[← Previous: Reading Apple Sales and Trends reports](02-apple-sales-reports.md) · [All guides](README.md) · [Next: Store commission explained →](04-store-commission.md)
