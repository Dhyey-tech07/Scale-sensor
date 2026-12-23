<div align="center">

<img src="assets/banner.svg" alt="App Store Refund Management Guide, a free guide by Scale Sensor" width="100%" />

# App Store Refund Management Guide

**Understand how App Store refunds and Google Play chargebacks really work, track every one of them, and prevent the ones you can.**

Free guides, checklists, templates and an open-source reference project for app developers, subscription teams and founders.

[![License: CC BY 4.0](https://img.shields.io/badge/docs-CC%20BY%204.0-blue.svg)](LICENSE-DOCS)
[![License: MIT](https://img.shields.io/badge/code-MIT-green.svg)](LICENSE)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![Last reviewed](https://img.shields.io/badge/last%20reviewed-Dec%202026-informational.svg)](#accuracy-and-sources)

[Start here](#start-here) · [Guides](#the-learning-path) · [Monitoring checklist](#refund-monitoring-checklist) · [Prevention](#refund-prevention-best-practices) · [Reference project](#free-reference-project-notification-receiver) · [Templates](#templates)

</div>

---

## Why this exists

A customer buys your subscription on Monday. On Thursday they ask Apple for a refund. On Saturday the money is gone, and access to your app may be revoked.

**Most developers never see it happen.** Refunds do not show up in your app, rarely show up in your analytics, and are easy to miss in store reports. Yet every refund is lost revenue, and a rising refund rate is often the first sign of a product, pricing or billing problem.

This repository explains how refunds work on both stores, what you are allowed to do about them, and how to build a simple process to track and reduce them.

> [!TIP]
> Part of the **Scale Sensor Learning series**: free, practical guides to the money side of running an app business.

## Who this is for

| You are... | You will learn how to... |
|---|---|
| **An indie developer** | See every refund, understand why it happened and stop the avoidable ones |
| **A subscription app team** | Handle refund notifications correctly and keep entitlements in sync |
| **A game studio** | Track refunds on consumables and spot abuse patterns early |
| **A backend engineer** | Receive and verify store notifications safely and reliably |
| **A founder or finance lead** | Know your real refund rate and what it costs each month |

## What you will be able to do

- [x] Explain **who decides a refund** on each store, and how long it takes
- [x] Read Apple's **refund notifications** and Google Play's **voided purchases**
- [x] Respond to Apple's **consumption requests** on time, with accurate data
- [x] Calculate your **refund rate** with one consistent definition
- [x] Run a **weekly refund review** and fix the causes behind recurring refunds

## Start here

New to this topic? Three steps, about 15 minutes.

| Step | Do this |
|:---:|---|
| **1** | Read [guide 01: understanding app refunds](guides/01-understanding-refunds.md) |
| **2** | Copy the [refund log](templates/refund-log-template.csv) and add last month's refunds |
| **3** | Run the [weekly refund review](templates/weekly-refund-review.md) once |

## How a refund happens

The two stores work very differently. On both, **the store decides**, not you.

```mermaid
flowchart LR
    A["Customer asks the store<br/>for a refund"] --> B{"Which store?"}
    B -->|"Apple App Store"| C["Apple may ask you for<br/>consumption information"]
    C --> D["Apple decides"]
    B -->|"Google Play"| E["Google or the card issuer<br/>refunds or charges back"]
    E --> F["Purchase is voided"]
    D --> G["You receive a notification<br/>and update access"]
    F --> G
```

| | Apple App Store | Google Play |
|---|---|---|
| **Who the customer asks** | Apple (for example through reportaproblem.apple.com or your app's refund request sheet) | Google Play, or their bank through a chargeback |
| **Who decides** | Apple | Google, or the card issuer for a chargeback |
| **Can you refund directly?** | No | Yes, through Play Console or the Play Developer API |
| **How you find out** | App Store Server Notifications (`REFUND`, `REFUND_DECLINED`, `REFUND_REVERSED`) | Real-time developer notifications and the Voided Purchases API |
| **Can you share information?** | Yes, when Apple sends a `CONSUMPTION_REQUEST` and the customer has consented | Yes, for chargebacks under review: Google sends a pending refund review notification and you can respond through the Review Refund API |

## Apple's consumption request in one minute

When a customer asks Apple for a refund on an eligible purchase, Apple can send your server a **`CONSUMPTION_REQUEST`** notification. It is Apple asking: *"Do you have information that helps us make a fair decision?"*

- **You have 12 hours** to respond with consumption information.
- **The response has a consent field.** Read Apple's current documentation on it before you build your response, because Apple does not accept a response where it is false.
- **Send accurate information.** How much of the purchase was used, whether it was delivered, and so on. Apple considers it, but Apple still decides.
- **Responding is optional.** Apple can approve or decline with or without your data.

Guide 03 walks through every field with examples.

> [!IMPORTANT]
> **The golden rule:** honest, accurate data builds a fair outcome. Inaccurate data is a policy risk.

## New in 2026: Google Play chargeback reviews

Google Play now lets developers take part in some chargeback decisions.

- When a chargeback needs developer review, Google sends a **pending refund review** real-time developer notification.
- You can respond **within 24 hours** through the **Review Refund API**, with your refund preference and optional evidence such as delivery and consumption details.
- Google says that for orders placed **after August 3, 2026**, chargeback costs are **shared between Google Play and developers**.

> [!WARNING]
> Tracking chargebacks is now a direct cost question, not only a reporting one.

Guide 04 covers the notification, the request fields and how to keep your evidence accurate.

## The learning path

| # | Guide | You will learn | Time |
|---|---|---|---|
| 01 | [Understanding app refunds](guides/01-understanding-refunds.md) | Why refunds happen, what they cost, and who decides | 6 min |
| 02 | [The Apple refund request process](guides/02-apple-refund-process.md) | The full journey from customer request to final notification | 8 min |
| 03 | [Responding to consumption requests](guides/03-consumption-requests.md) | Every field, consent rules and the 12 hour window | 10 min |
| 04 | [Google Play refunds and chargebacks](guides/04-google-play-refunds-and-chargebacks.md) | Refunds, chargebacks, the Review Refund API, voided purchases and revoking access | 12 min |
| 05 | [Receiving store notifications safely](guides/05-receiving-notifications.md) | Verifying signatures, avoiding duplicates, sandbox vs production | 10 min |
| 06 | [Measuring your refund rate](guides/06-refund-rate.md) | One definition, the right period, and what "normal" looks like for you | 6 min |
| 07 | [Refund prevention best practices](guides/07-refund-prevention.md) | Pricing, trials, onboarding and support that prevent refunds | 8 min |
| 08 | [Spotting refund abuse](guides/08-refund-abuse.md) | Patterns that suggest abuse, and fair ways to respond | 7 min |

## Refund monitoring checklist

Run this every week. It takes 15 minutes once it is set up.

**Setup (once)**
- [ ] App Store Server Notifications (Version 2) are enabled for **production and sandbox**
- [ ] Your server **verifies the signature** of every notification before trusting it
- [ ] Google Play real-time developer notifications are connected, including **pending refund reviews** for chargebacks
- [ ] You check the **Voided Purchases API** regularly, so nothing is missed
- [ ] Refunded purchases **revoke access** in your app automatically

**Every week**
- [ ] Count refunds by store, product and country
- [ ] Compare the refund rate with last week and last month
- [ ] Read the reasons, where available, and group them
- [ ] Check for repeat refunders and unusual spikes
- [ ] Pick **one cause to fix** this week and write it down

## Refund prevention best practices

Most refunds are not fraud. They are confusion, surprise or disappointment. These fix the common causes.

| Cause | What prevents it |
|---|---|
| **"I didn't know I'd be charged"** | Show the price and renewal terms clearly before the purchase. Remind users before a trial converts |
| **"I bought it by accident"** | Add a clear confirmation step for paid actions, especially in games and kids' content |
| **"It didn't work"** | Deliver purchases instantly, and make **Restore Purchases** easy to find |
| **"It wasn't what I expected"** | Make screenshots and descriptions match the real product. Offer a trial where it makes sense |
| **"I couldn't cancel"** | Link to subscription management inside your app. People who can't cancel ask for refunds |
| **"Nobody answered me"** | Put a support contact in the app and reply fast. A quick answer often prevents a refund request |

## Formula cheat sheet

| Metric | Formula | Watch out for |
|---|---|---|
| **Refund rate (count)** | Refunded transactions ÷ Paid transactions | Use the same period and the same stores for both |
| **Refund rate (money)** | Refunded amount ÷ Paid amount | Convert both at the same exchange rate rules |
| **Revenue lost to refunds** | Sum of refunded amounts | Count it on the day the refund happened, not the purchase day |
| **Refunds per 1,000 buyers** | Refunds ÷ Buyers × 1,000 | Easier to explain to a team than a small percentage |

> [!TIP]
> Pick count or money and stick with it. Mixing them makes trends meaningless.

## 7 refund mistakes that cost real money

1. **Not listening for notifications at all.** Without them you learn about refunds weeks later, from a report.
2. **Not revoking access.** A refunded customer who keeps premium features costs you twice.
3. **Ignoring sandbox vs production.** Test refunds mixed into real numbers make your refund rate meaningless.
4. **Processing the same notification twice.** Stores retry. Use the notification's unique ID so each event counts once.
5. **Forgetting reversals.** When Apple reverses a refund, the money comes back. Restore access and correct your numbers, or your refund rate stays too high.
6. **Sending inaccurate consumption data.** Report what really happened. Accuracy is a policy requirement, not a tactic.
7. **Measuring the rate differently every month.** One definition, one period, every time.

## Free reference project: notification receiver

A small, open-source example server that shows the **correct pattern** for receiving store notifications. It is a learning project, not a product.

> [!NOTE]
> **In development.** The reference project is being built in the open. Watch or star this repository to see it land.

```bash
git clone https://github.com/ScaleSensor/app-store-refund-management-guide.git
cd app-store-refund-management-guide/examples/notification-receiver
npm install
npm start
```

**What it demonstrates**

- Verifying Apple's signed notifications with **Apple's official App Store Server Library**
- Saving the raw notification first, then processing it
- Ignoring duplicates using the notification's unique ID
- Replying quickly so the store does not retry needlessly
- Logging refunds to a simple file you can open in a spreadsheet

> [!NOTE]
> **It never stores real customer data in this repository.** Sample notifications are invented. Read the source, it is short on purpose.

## Templates

| Template | Use it for |
|---|---|
| [Refund log](templates/refund-log-template.csv) | One row per refund: date, store, product, country, reason |
| [Weekly refund review](templates/weekly-refund-review.md) | The 15 minute checklist above, ready to copy |
| [Refund reason tracker](templates/refund-reason-tracker.csv) | Grouping reasons so you can fix the biggest one first |

Works in Google Sheets, Excel and Numbers.

## Repository structure

```text
app-store-refund-management-guide/
├── guides/                    Step-by-step guides, read in order (01 to 08)
├── examples/
│   └── notification-receiver/ Open-source reference server (Node.js)
├── templates/                 Refund log, weekly review, reason tracker
├── sample-data/               Invented notifications and reports for practice
├── assets/                    Images used in this README
├── glossary.md                Every term in plain language
├── CONTRIBUTING.md            How to suggest fixes and improvements
├── LICENSE                    MIT, for the code
└── LICENSE-DOCS               CC BY 4.0, for the guides and templates
```

## Accuracy and sources

Store rules change. Every guide links to the official page it is based on, and carries a "last reviewed" date.

**Found something out of date?** [Open an issue](../../issues/new). Corrections with a link to the official source get merged first.

<details>
<summary><strong>Official sources used in this README</strong></summary>

- Apple: [App Store Server API](https://developer.apple.com/documentation/appstoreserverapi)
- Apple: [Send Consumption Information](https://developer.apple.com/documentation/appstoreserverapi/send-consumption-information-v1)
- Apple: [Support customers and handle refunds (WWDC21)](https://developer.apple.com/videos/play/wwdc2021/10175/)
- Apple: [Explore App Store server APIs for In-App Purchase (WWDC24)](https://developer.apple.com/videos/play/wwdc2024/10062/)
- Google: [Voided Purchases API](https://developers.google.com/android-publisher/voided-purchases)
- Google: [purchases.voidedpurchases reference](https://developers.google.com/android-publisher/api-ref/rest/v3/purchases.voidedpurchases)
- Google: [Manage subscriptions and one-time purchases](https://developer.android.com/google/play/billing/manage-purchases)
- Google: [Fight fraud and abuse](https://developer.android.com/google/play/billing/security)
- Google: [orders.reviewrefund reference](https://developers.google.com/android-publisher/api-ref/rest/v3/orders/reviewrefund)
- Google: [Help Google dispute chargebacks](https://developer.android.com/google/play/billing/provide-refund-and-chargeback-suggestions)
- Google: [Updates to refund protection and chargeback cost responsibility](https://support.google.com/googleplay/android-developer/answer/17068375)

</details>

## Contributing

Contributions are welcome, especially from people who have handled refunds in production.

- **Spotted an error?** Open an issue with a link to the official source.
- **Have a better example?** Open a pull request. Keep it short and use invented data.
- **New to open source?** Look for issues labelled `good first issue`.

Please read [CONTRIBUTING.md](CONTRIBUTING.md) first. Never include real transaction IDs, customer details or credentials in an issue or pull request.

## The Scale Sensor Learning series

| Repository | Topic |
|---|---|
| [mobile-app-revenue-analytics](https://github.com/ScaleSensor/mobile-app-revenue-analytics) | Reading store revenue, commission, currency, ROAS and payback |
| **app-store-refund-management-guide** (you are here) | How App Store refunds and Google Play chargebacks work, and how to monitor and prevent them |
| [app-review-analysis-guide](https://github.com/ScaleSensor/app-review-analysis-guide) | Finding bugs, complaints and sentiment in reviews, and replying well |
| [mobile-app-aso-checklist](https://github.com/ScaleSensor/mobile-app-aso-checklist) | Title, keywords, screenshots, ratings and store listing conversion |

## Want this done automatically?

This repository teaches you how to do it by hand. **[Refund Sensor](https://refundsensor.com/?utm_source=github&utm_medium=readme&utm_campaign=app-store-refund-management-guide)** handles the Apple side for you.

It answers every Apple refund request inside Apple's response window (about 12 hours) and tracks the outcome, so you can see exactly what you kept. Apple's several notifications for one refund are folded into a single timeline, every approved refund, declined request and reversal is saved against its original order, and refund reasons are broken down by app, product and country. Official store APIs only, no SDK and no app update.

**The quiet bleed, stopped.** [Start free](https://refundsensor.com/?utm_source=github&utm_medium=readme&utm_campaign=app-store-refund-management-guide), no credit card required.

## License

- **Guides and templates:** [Creative Commons Attribution 4.0](LICENSE-DOCS). Share and adapt them freely, with credit.
- **Code (`examples/`):** [MIT License](LICENSE).

---

<div align="center">

Made by the team at **[Scale Sensor](https://scalesensor.com/?utm_source=github&utm_medium=readme&utm_campaign=app-store-refund-management-guide)**: one platform for the whole app business.

<sub>App Store and Apple are trademarks of Apple Inc. Google Play is a trademark of Google LLC. This project is not affiliated with or endorsed by Apple or Google. Nothing here is financial, tax or legal advice.</sub>

[Website](https://scalesensor.com) · [GitHub](https://github.com/ScaleSensor) · [LinkedIn](https://www.linkedin.com/company/scalesensor/) · [X](https://x.com/ScaleSensor)

</div>
