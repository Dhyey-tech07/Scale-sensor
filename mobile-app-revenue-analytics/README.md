<div align="center">

<img src="assets/banner.svg" alt="Mobile App Revenue Analytics, a free guide by Scale Sensor" width="100%" />

# Mobile App Revenue Analytics

**Learn to read your App Store and Google Play revenue the right way, from customer price to the money that reaches your bank.**

Free guides, formulas, templates and an open-source CLI for app developers, founders and growth teams.

[![License: CC BY 4.0](https://img.shields.io/badge/docs-CC%20BY%204.0-blue.svg)](LICENSE-DOCS)
[![License: MIT](https://img.shields.io/badge/code-MIT-green.svg)](LICENSE)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![Last reviewed](https://img.shields.io/badge/last%20reviewed-Dec%202026-informational.svg)](#accuracy-and-sources)

[Start here](#start-here) · [Guides](#the-learning-path) · [Free CLI tool](#free-tool-revenue-cli) · [Formulas](#formula-cheat-sheet) · [Common mistakes](#8-mistakes-that-quietly-cost-app-teams-money) · [Templates](#templates)

</div>

---

## Why this exists

You open App Store Connect and see one number. Google Play Console shows another. Your ad dashboards claim a third. Your bank deposit is a fourth.

**Usually, all four are correct.** They just measure different things, on different days, in different currencies and time zones.

This repository explains, in plain language, why those numbers differ and how to turn them into one figure you can trust. Every guide is written for people who build and run apps, not for accountants.

> [!TIP]
> Part of the **Scale Sensor Learning series**: free, practical guides to the money side of running an app business.

## Who this is for

| You are... | You will learn how to... |
|---|---|
| **An indie developer** | Understand what you actually earned this month and why it differs from the payout |
| **A subscription app team** | Read renewals, refunds and commission correctly across both stores |
| **A game studio** | Combine in-app purchases with ad revenue into one net figure |
| **A UA or growth team** | Calculate ROAS, CPI and payback from real store revenue, not ad platform claims |
| **A founder or finance lead** | Reconcile store reports with bank deposits at month end |

## What you will be able to do

- [x] Explain the difference between **customer price, revenue after tax and payout**
- [x] Read an **Apple Sales and Trends** report and a **Google Play earnings** report line by line
- [x] Convert currencies **at the right rate** and stop mixing time zones
- [x] Calculate **profit, ROAS, CPI, eCPM and payback day** with consistent definitions
- [x] Explain to your team **why the bank deposit never matches the dashboard**

## Start here

New to this topic? Three steps, about 15 minutes.

| Step | Do this |
|:---:|---|
| **1** | Read [guide 01: the three revenue numbers](guides/01-three-revenue-numbers.md) |
| **2** | Open the [practice Apple report](sample-data/apple-sales-sample.txt) and find one refund row |
| **3** | Copy the [app P&L template](templates/app-pnl-template.csv) and fill in last month |

## The core idea: one sale, three numbers

Every store sale can be described by three different numbers. Most reporting mistakes come from mixing them.

```mermaid
flowchart LR
    A["Customer paid<br/>€11.90"] -->|"minus VAT (19%)"| B["Revenue after tax<br/>€10.00"]
    B -->|"minus store commission (15%)"| C["Your payout<br/>€8.50"]
```

| Number | What it means | Where you see it |
|---|---|---|
| **Customer paid** (gross) | What the buyer was charged, including sales tax or VAT | Apple: *Customer Price*. Google: amount charged to the buyer |
| **Revenue after tax** (net) | What is left after tax the store collects and pays for you | Calculated from the reports |
| **Payout** (proceeds) | What is left after the store commission. This is your money | Apple: *Developer Proceeds*. Google: earnings report |

*Simplified example with invented numbers. Real rates depend on country, product type and your commission tier.*

> [!TIP]
> **Rule of thumb:** pick one of the three as your "revenue" and use it everywhere. Most teams use **payout**, because that is what pays salaries.

## The learning path

Work through the guides in order, or jump to the one you need.

| # | Guide | You will learn | Time |
|---|---|---|---|
| 01 | [The three revenue numbers](guides/01-three-revenue-numbers.md) | Gross vs net vs payout, with worked examples | 5 min |
| 02 | [Reading Apple Sales and Trends reports](guides/02-apple-sales-reports.md) | Every key column, product type codes, refunds as negative units | 10 min |
| 03 | [Reading Google Play financial reports](guides/03-google-play-reports.md) | Earnings report vs estimated sales report, and which one to trust | 10 min |
| 04 | [Store commission explained](guides/04-store-commission.md) | How store fees work, and the programs that lower your rate | 7 min |
| 05 | [Currency conversion done right](guides/05-currency-conversion.md) | Which exchange rate to use, and why "today's rate" is wrong | 6 min |
| 06 | [Time zones and report delays](guides/06-time-zones-and-delays.md) | Why your "yesterday" changes after you look at it | 6 min |
| 07 | [Ad spend, ROAS and profit](guides/07-roas-and-profit.md) | Blended vs platform ROAS, CPI, and true profit | 8 min |
| 08 | [Cohorts and payback day](guides/08-cohorts-and-payback.md) | When a group of installs pays back its acquisition cost | 8 min |
| 09 | [Reconciling with your bank](guides/09-bank-reconciliation.md) | A month-end checklist from store report to deposit | 7 min |

## Apple vs Google at a glance

| | Apple App Store | Google Play |
|---|---|---|
| **Report for accounting** | Payments and Financial Reports | Monthly earnings report |
| **Fast, estimated report** | Sales and Trends (daily) | Estimated sales report (updated daily) |
| **A "day" in downloaded reports** | Pacific Time (PT) | UTC |
| **How refunds appear** | Negative *Units* and *Customer Price* | Separate refund transactions |
| **Final numbers arrive** | After financial reports close | Earnings report, usually early the following month |
| **Access you need** | Sales, Finance or Admin role | "View financial data" permission |

> [!IMPORTANT]
> **Estimated reports are for spotting trends. Financial and earnings reports are for accounting.** Never close your books on an estimate.

## Store commission at a glance

| Store | Typical rate | Common reduced rate |
|---|---|---|
| **Apple App Store** | 30% | 15% in the App Store Small Business Program, and on auto-renewable subscriptions after one year of paid service |
| **Google Play** | Tiered by annual earnings and product type | Google changed its fee structure in 2026. Check [Google's current fee page](https://support.google.com/googleplay/android-developer/answer/16954621) for your market |

> [!WARNING]
> Different terms can apply in some regions. Always confirm your rate with the store's own documentation. [Guide 04](guides/04-store-commission.md) links to each one.

## Formula cheat sheet

Use one definition per metric across your whole team. These are the standard ones.

| Metric | Formula | Watch out for |
|---|---|---|
| **Profit** | Revenue − Ad spend | Use the same revenue basis (gross, net or payout) every time |
| **ROAS** | Revenue ÷ Ad spend | Platform ROAS counts only what that platform claims. Blended ROAS counts everything |
| **Margin** | Profit ÷ Revenue | Undefined when revenue is zero. Show a dash, not 0% |
| **CPI** | Ad spend ÷ Installs | Use one install source. Do not add store installs to ad network installs |
| **Revenue per install** | Revenue ÷ Installs | Not the same as revenue per active user |
| **eCPM** | Ad revenue ÷ Impressions × 1,000 | Only include sources that report both revenue and impressions |
| **CTR** | Clicks ÷ Impressions × 100 | Compare within one network. Definitions differ between networks |
| **Refund rate** | Refunds ÷ Paid transactions (same period) | Count both in the same unit: transactions or money, not a mix |
| **Payback day** | First day a cohort's total revenue ≥ its acquisition cost | Young cohorts have not had time to pay back yet |

## 8 mistakes that quietly cost app teams money

1. **Comparing the dashboard with the bank deposit.** Payout timing, exchange rates, bank fees and withholding tax all sit in between. Reconcile with the financial reports, not the dashboard.
2. **Mixing time zones.** Apple's downloaded reports use Pacific Time. Google uses UTC. Your ad accounts use their own time zone. Align every source to one calendar before you compare days.
3. **Converting at today's exchange rate.** Convert each day's revenue at the rate for **that day**. Otherwise last month's numbers change every time the euro moves.
4. **Adding up different currencies first.** Convert each row, then add. Never sum yen and dollars and convert the total.
5. **Closing the month on estimates.** Google's estimated sales report and Apple's Sales and Trends are estimates. Wait for the earnings and financial reports.
6. **Forgetting refunds.** In Apple reports refunds are negative units on their own rows. Filter them out by accident and revenue looks higher than it is.
7. **Counting installs twice.** Stores count installs. Ad networks count the installs they claim credit for. Adding both inflates installs and makes CPI look better than reality.
8. **Treating "no data yet" as zero.** Stores publish reports with a delay. A missing day usually means "not arrived", not "$0". Show the gap, and re-import recent days because stores revise them.

## Free tool: `revenue-cli`

A small, dependency-free Python script that reads your store report files and prints a clean daily summary.

> [!NOTE]
> **In development.** The tool is being built in the open. The output below shows what it will print. Watch or star this repository to see it land.

```bash
git clone https://github.com/ScaleSensor/mobile-app-revenue-analytics.git
cd mobile-app-revenue-analytics
python tools/revenue-cli/revenue_cli.py sample-data/apple-sales-sample.txt
```

```text
Date        Country  Units  Refunds  Payout (USD)
2026-11-01  US         412       -6       1,284.10
2026-11-01  DE          97       -1         301.55
2026-11-01  JP          58        0         177.92
-------------------------------------------------
Total                  567       -7       1,763.57
(sample data, invented numbers)
```

**What it does**

- Reads Apple Summary Sales reports and Google Play earnings reports (CSV or TSV)
- Separates purchases, renewals and refunds
- Converts each row to your currency at a rate you supply, per day
- Prints a summary or writes a clean CSV for your spreadsheet

> [!NOTE]
> **Your data stays on your machine.** The tool only reads local files. It makes no network calls and sends nothing anywhere. Read the source, it is short on purpose.

Requires Python 3.9 or newer. No packages to install.

## Templates

| Template | Use it for |
|---|---|
| [App P&L sheet](templates/app-pnl-template.csv) | Monthly revenue, store fees, ad spend and profit per app |
| [Month-end reconciliation checklist](templates/month-end-checklist.md) | Matching store reports to bank deposits, step by step |
| [Metric definitions sheet](templates/metric-definitions.md) | Agreeing on one definition per metric across your team |

Works in Google Sheets, Excel and Numbers.

## Repository structure

```text
mobile-app-revenue-analytics/
├── guides/            Step-by-step guides, read in order (01 to 09)
├── tools/
│   └── revenue-cli/   Free open-source report reader (Python, no dependencies)
├── templates/         P&L sheet, reconciliation checklist, metric definitions
├── sample-data/       Invented example reports for practice
├── assets/            Images used in this README
├── glossary.md        Every term in plain language
├── CONTRIBUTING.md    How to suggest fixes and improvements
├── LICENSE            MIT, for the code
└── LICENSE-DOCS       CC BY 4.0, for the guides and templates
```

## Accuracy and sources

Store rules change. Every guide links to the official page it is based on, and carries a "last reviewed" date.

**Found something out of date?** [Open an issue](../../issues/new). Corrections with a link to the official source get merged first.

<details>
<summary><strong>Official sources used in this README</strong></summary>

- Apple: [Summary Sales Report fields](https://developer.apple.com/help/app-store-connect/reference/reporting/summary-sales-report/)
- Apple: [Product type identifiers](https://developer.apple.com/help/app-store-connect/reference/reporting/product-type-identifiers)
- Apple: [Download and view Sales and Trends reports](https://developer.apple.com/help/app-store-connect/view-sales-and-trends/download-and-view-reports/)
- Apple: [Sales and Trends reports availability](https://developer.apple.com/help/app-store-connect/reference/reporting/sales-and-trends-reports-availability/)
- Apple: [Financial report fields](https://developer.apple.com/help/app-store-connect/reference/reporting/financial-report-fields/)
- Apple: [App Store Small Business Program](https://developer.apple.com/app-store/small-business-program/)
- Google: [Download and export monthly reports](https://support.google.com/googleplay/android-developer/answer/6135870)
- Google: [Download sales and payout reports](https://support.google.com/googleplay/android-developer/answer/2482017)
- Google: [Service fees](https://support.google.com/googleplay/android-developer/answer/112622)
- Google: [Understanding Google Play's lower service fees](https://support.google.com/googleplay/android-developer/answer/16954621)

</details>

## Contributing

Contributions are welcome, especially from people who have fought these numbers in real life.

- **Spotted an error?** Open an issue with a link to the official source.
- **Have a better example?** Open a pull request. Keep it short and use invented numbers.
- **New to open source?** Look for issues labelled `good first issue`.

Please read [CONTRIBUTING.md](CONTRIBUTING.md) first. Never include real revenue, account IDs or customer data in an issue or pull request.

## The Scale Sensor Learning series

| Repository | Topic |
|---|---|
| **mobile-app-revenue-analytics** (you are here) | Reading store revenue, commission, currency, ROAS and payback |
| [app-store-refund-management-guide](https://github.com/ScaleSensor/app-store-refund-management-guide) | How App Store refunds and Google Play chargebacks work, and how to monitor and prevent them |
| [app-review-analysis-guide](https://github.com/ScaleSensor/app-review-analysis-guide) | Finding bugs, complaints and sentiment in reviews, and replying well |
| [mobile-app-aso-checklist](https://github.com/ScaleSensor/mobile-app-aso-checklist) | Title, keywords, screenshots, ratings and store listing conversion |

## Want this done automatically?

This repository teaches you how to do it by hand. **[Revenue Sensor](https://revenuesensor.com/?utm_source=github&utm_medium=readme&utm_campaign=mobile-app-revenue-analytics)** puts these numbers together for you, every day.

It connects App Store Connect and Google Play, your ad networks (Google Ads, Meta, TikTok, Apple Search Ads, Unity Ads) and your ad monetization (AdMob, AppLovin MAX) in one place. You get **real profit and true ROAS for every app**, with **one net figure after commission, tax and refunds**, per app, country and day. You can switch between what the customer paid, the amount after tax and your payout: the same three numbers this guide teaches. Official APIs and store report exports only, no SDK and no app update.

**One number, not nine.** [Start free](https://revenuesensor.com/?utm_source=github&utm_medium=readme&utm_campaign=mobile-app-revenue-analytics), no credit card required.

## License

- **Guides and templates:** [Creative Commons Attribution 4.0](LICENSE-DOCS). Share and adapt them freely, with credit.
- **Code (`tools/`):** [MIT License](LICENSE).

---

<div align="center">

Made by the team at **[Scale Sensor](https://scalesensor.com/?utm_source=github&utm_medium=readme&utm_campaign=mobile-app-revenue-analytics)**: one platform for the whole app business.

<sub>App Store and Apple are trademarks of Apple Inc. Google Play is a trademark of Google LLC. This project is not affiliated with or endorsed by Apple or Google. Nothing here is financial, tax or legal advice.</sub>

[Website](https://scalesensor.com) · [GitHub](https://github.com/ScaleSensor) · [LinkedIn](https://www.linkedin.com/company/scalesensor/) · [X](https://x.com/ScaleSensor)

</div>
