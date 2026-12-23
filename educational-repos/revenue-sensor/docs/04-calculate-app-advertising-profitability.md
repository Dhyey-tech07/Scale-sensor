# How to calculate app advertising profitability

**By the end you will be able to calculate ROAS, CPI, revenue per install, profit and payback day for a cohort of installs, and set a target ROAS that actually means break-even for your app.**

**Time:** 15 min · **Level:** Intermediate · **You need:** your combined revenue sheet (see [tutorial 02](02-track-mobile-app-revenue.md)), ad spend per network, install counts, ideally revenue by install date · **Last reviewed:** December 2026

## What you will learn

- The difference between blended ROAS, platform ROAS and cohort ROAS, and when to use each
- How to calculate CPI and revenue per install without counting installs twice
- How to find the day a cohort pays back its cost
- How to turn "we need 100% ROAS" into a target that matches your revenue basis

```mermaid
flowchart LR
    A["Ad spend<br/>(per network)"] --> D["CPI"]
    B["Installs<br/>(one source)"] --> D
    C["Revenue<br/>(payout basis)"] --> E["ROAS and profit"]
    A --> E
    E --> F["Payback day<br/>per cohort"]
```

## Step 1: Fix the revenue basis for every formula

Every profitability number divides or subtracts revenue and ad spend. If revenue is customer paid in one place and payout in another, the numbers cannot be compared.

Use the basis you chose in [tutorial 01](01-the-three-revenue-numbers.md). This tutorial uses **payout**, because ad spend is real money you paid, so it should be compared with real money you received.

> [!IMPORTANT]
> Ad platforms report revenue the way they measure it, which may be before store commission and tax. Check each platform's own settings. A platform showing "120% ROAS" may be below break-even on payout. Never compare a platform's ROAS with your own target until you know which basis it uses.

**Done when:** your [metric definitions](../templates/metric-definitions.md) say "ROAS revenue = payout".

## Step 2: Collect ad spend in the same currency and calendar

For each ad network, export spend by day. Convert it to your reporting currency at each day's rate, the same way you convert revenue. Note each ad account's time zone; compare spend and revenue by week, not by single day.

| Column | Example |
|---|---|
| `date` | 2026-11-02 |
| `network` | Network A |
| `campaign` | US subscription test |
| `spend_usd` | 412.50 |
| `installs_claimed` | 190 |

**Done when:** you have one spend table in one currency for every network.

## Step 3: Calculate CPI from one install source

```text
CPI = Ad spend / Installs
```

Pick one install source per metric and stick to it:

- **Paid CPI:** spend divided by the installs your attribution source credits to ads.
- **Blended CPI:** spend divided by all store installs (organic included).

Never add store installs to ad network installs. The store already counts the installs the networks claim, so adding them counts the same people twice and makes CPI look better than it is.

**Done when:** your definitions file names the install source for CPI.

## Step 4: Calculate revenue per install and profit

```text
Revenue per install = Revenue / Installs
Profit              = Revenue - Ad spend
Margin              = Profit / Revenue   (show a dash when revenue is 0)
```

Revenue per install tells you what an average install is worth. Compare it with CPI: if revenue per install is below CPI, that group of installs has not yet paid for itself.

Profit here means revenue minus ad spend. If you want a fuller picture, subtract other costs too, but keep this definition fixed in your weekly sheet so weeks stay comparable.

**Done when:** you have profit for last week on your payout basis.

## Step 5: Calculate blended, platform and cohort ROAS

```text
ROAS = Revenue / Ad spend
```

There are three useful versions. They answer different questions.

| Version | Revenue | Spend | Answers |
|---|---|---|---|
| **Blended ROAS** | All app revenue in the period (organic and renewals too) | All ad spend in the period | Is the business making more than it spends on ads? |
| **Platform ROAS** | Revenue that one platform attributes to itself | Spend on that platform | Which campaign or network is relatively better? |
| **Cohort ROAS (day N)** | Revenue from installs of one week, by day N after install | What those installs cost | Has this group of users paid back yet? |

Platform claims overlap and are measured differently by each network, so the sum of platform-claimed revenue is not your revenue. Use your store data for the real total.

**Done when:** you can state all three for last month and explain why they differ.

## Step 6: Find the payback day for each cohort

A cohort is all users who installed in one period, for example one week. Track its cumulative revenue by days since install.

```text
Payback day = first day on which cumulative cohort revenue >= cohort acquisition cost
```

Young cohorts have not had time to pay back. A two-week-old cohort with "no payback yet" is not a failure. Compare cohorts at the same age (day 7 with day 7, day 30 with day 30).

> [!TIP]
> Subscription apps often pay back slowly and then keep earning through renewals. Look at the shape of the curve, not just the day 7 number.

**Done when:** each weekly cohort in your sheet shows day 7, day 30 and payback day (or "not yet").

## Step 7: Set a target ROAS that matches your basis

On a payout basis, break-even ROAS is 100%: every 1.00 spent returns 1.00 you keep. If someone uses a different basis, convert the target:

```text
Break-even ROAS on customer-paid basis = 1 / (payout / customer paid)
```

You usually cannot wait for full payback before deciding, so set an early target. Use history: if older cohorts earned, say, 40% of their day 180 revenue by day 30, then a cohort that should break even by day 180 needs about 40% ROAS by day 30.

```text
Day 30 target ROAS = Break-even ROAS x (Day 30 revenue / Day 180 revenue, from older cohorts)
```

**Done when:** your team has one written target, with its basis and day, for example "Day 30 ROAS on payout of at least 40%".

## Worked example

Example Studio ran ads for Example App in the week starting 2026-11-02. All numbers are invented, in USD, on payout basis.

| Input | Value |
|---|---:|
| Spend, Network A | 2,000.00 |
| Spend, Network B | 1,000.00 |
| Total spend | 3,000.00 |
| Installs credited to ads | 1,500 |
| All app payout that week (all users) | 5,400.00 |
| Network A claimed revenue | 1,400.00 |
| Network B claimed revenue | 1,100.00 |

The math:

| Metric | Math | Result |
|---|---|---:|
| Paid CPI | 3,000 / 1,500 | 2.00 |
| Blended ROAS | 5,400 / 3,000 | 180% |
| Weekly profit | 5,400 - 3,000 | 2,400.00 |
| Platform ROAS, A | 1,400 / 2,000 | 70% |
| Platform ROAS, B | 1,100 / 1,000 | 110% |

Blended ROAS is high because it includes organic users and renewals from earlier months. Network B looks better than Network A, but only relative to each other.

Now the cohort of those 1,500 installs:

| Days since install | Cumulative payout | Cohort ROAS | Revenue per install |
|---:|---:|---:|---:|
| 0 | 300.00 | 300 / 3,000 = 10% | 0.20 |
| 7 | 1,200.00 | 40% | 0.80 |
| 30 | 2,850.00 | 95% | 1.90 |
| 38 | 3,015.00 | 100.5% | 2.01 |

Payback day is **day 38**, the first day cumulative payout (3,015.00) is at least the cost (3,000.00). At day 30, revenue per install (1.90) was still below CPI (2.00).

## Try it yourself

A cohort cost 1,200.00 and brought 800 installs. Cumulative payout was 360.00 at day 7, 1,080.00 at day 30 and 1,320.00 at day 60. Calculate CPI, cohort ROAS at days 7, 30 and 60, and say when it paid back. Then: if payout is 70% of customer paid for this app, what is break-even ROAS on a customer-paid basis?

<details>
<summary><strong>Show the answer</strong></summary>

- CPI: 1,200 / 800 = **1.50**
- Day 7 ROAS: 360 / 1,200 = **30%**
- Day 30 ROAS: 1,080 / 1,200 = **90%**
- Day 60 ROAS: 1,320 / 1,200 = **110%**

It paid back somewhere between day 30 and day 60. You need daily data to name the exact day.

Break-even on a customer-paid basis: 1 / 0.70 = **142.9%**. A platform reporting 120% on customer paid would be losing money on payout.

</details>

## Common mistakes

- **Mixing revenue bases between ROAS and target.** Fix: one basis for both, written down.
- **Adding platform-claimed revenue together.** Fix: use store revenue for totals; use platform ROAS only to compare campaigns.
- **Adding store and network installs.** Fix: one install source per CPI definition.
- **Judging young cohorts on payback.** Fix: compare cohorts at the same age.
- **A target with no day attached.** Fix: say "day 30 ROAS of X%", not just "X% ROAS".

## Checklist

- [ ] ROAS, profit and CPI use the same revenue basis
- [ ] Ad spend is in the reporting currency, converted per day
- [ ] CPI uses one named install source
- [ ] I track blended, platform and cohort ROAS separately
- [ ] Each cohort shows day 7, day 30 and payback day
- [ ] Our target ROAS has a basis and a day

## Official sources

- Apple: [Summary Sales Report fields](https://developer.apple.com/help/app-store-connect/reference/reporting/summary-sales-report/)
- Apple: [Financial report fields](https://developer.apple.com/help/app-store-connect/reference/reporting/financial-report-fields/)
- Google: [Download and export monthly reports](https://support.google.com/googleplay/android-developer/answer/6135870)
- Google: [Service fees](https://support.google.com/googleplay/android-developer/answer/112622)

---

[← Previous: How to understand Google Play Console financial data](03-understand-google-play-console-data.md) · [All tutorials](README.md) · [Next: How to organize app performance data in one weekly sheet →](05-organize-app-performance-data.md)

<sub>Want this done automatically? Revenue Sensor connects App Store Connect, Google Play and your ad networks and shows real profit and true ROAS for every app, one net figure after commission, tax and refunds, per app, country and day. [Start free](https://revenuesensor.com/?utm_source=github&utm_medium=docs&utm_campaign=revenue-sensor-tutorials), no credit card required.</sub>
