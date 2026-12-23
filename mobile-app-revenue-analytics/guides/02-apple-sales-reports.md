# 02. Reading Apple Sales and Trends reports

> [!NOTE]
> **Draft outline.** The full step-by-step tutorial is being written. This page shows exactly what it will cover.

**Time to read:** 10 min · **Level:** Beginner · **Last reviewed:** December 2026

## You will learn

- Where to download a Summary Sales Report
- What the key columns mean, including Units, Developer Proceeds and Customer Price
- How to read product type identifiers
- How refunds appear as negative units

## Before you start

- An App Store Connect role that can see Sales and Trends (Sales, Finance or Admin)
- At least one app with sales

## Steps this guide will walk through

1. Open Sales and Trends in App Store Connect and choose Reports
2. Download a daily Summary Sales Report for one day
3. Open the file in a spreadsheet (it is tab-separated)
4. Read the Product Type Identifier column to tell apps, in-app purchases and subscriptions apart
5. Multiply Units by Developer Proceeds to get the payout per row
6. Filter rows with negative Units to find refunds
7. Note the currency columns before adding anything up

## Worked example

The sample file `sample-data/apple-sales-sample.txt` has ten invented rows for an app called Example App, including one refund. The guide walks through each row.

## Common mistakes

- Summing Developer Proceeds without multiplying by Units
- Adding rows in different currencies together
- Filtering out negative rows and losing the refunds

## Official sources

- Apple: [Summary Sales Report fields](https://developer.apple.com/help/app-store-connect/reference/reporting/summary-sales-report/)
- Apple: [Product type identifiers](https://developer.apple.com/help/app-store-connect/reference/reporting/product-type-identifiers)
- Apple: [Download and view Sales and Trends reports](https://developer.apple.com/help/app-store-connect/view-sales-and-trends/download-and-view-reports/)
- Apple: [Sales and Trends reports availability](https://developer.apple.com/help/app-store-connect/reference/reporting/sales-and-trends-reports-availability/)

---

[← Previous: The three revenue numbers](01-three-revenue-numbers.md) · [All guides](README.md) · [Next: Reading Google Play financial reports →](03-google-play-reports.md)
