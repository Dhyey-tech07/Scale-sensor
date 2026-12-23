# How app refunds work on the App Store and Google Play

**By the end you will have a one-page map of how a refund moves through each store, what you can and cannot do about it, and what one refund really costs your app.**

**Time:** 12 min · **Level:** Beginner · **You need:** access to App Store Connect and/or Play Console, and a spreadsheet · **Last reviewed:** December 2026

## What you will learn

- Who the customer asks for a refund on each store, and who makes the decision
- The few things you are allowed to do (and the things you are not)
- How your server finds out that a refund happened
- How to work out what a single refund costs you, on each store

## The two flows side by side

The most important idea in this whole series: **on both stores, the store decides**. You can inform the decision in some cases, and on Google Play you can also refund directly. You can never block a refund the store has approved.

```mermaid
flowchart LR
    A["Customer wants<br/>money back"] --> B{"Which store?"}
    B -->|App Store| C["Asks Apple"]
    C --> D["Apple may send a<br/>CONSUMPTION_REQUEST"]
    D --> E["Apple decides"]
    E --> F["REFUND or<br/>REFUND_DECLINED"]
    B -->|Google Play| G["Asks Google, you,<br/>or their bank"]
    G --> H["Refund or<br/>chargeback"]
    H --> I["Purchase voided"]
    F --> J["You update access<br/>and your log"]
    I --> J
```

## Step 1: Learn who the customer asks

Start by understanding where the request goes, because that decides what you can see.

| | Apple App Store | Google Play |
|---|---|---|
| **Where the customer asks** | Apple, for example through reportaproblem.apple.com or the refund request sheet your app can show with StoreKit's `beginRefundRequest` | Google Play, you (the developer), or their bank through a chargeback |
| **Who decides** | Apple | Google for a Play refund, you for a refund you issue, the card issuer for a chargeback |
| **Can you refund directly?** | No | Yes, in Play Console or with the Play Developer API |

A customer who emails you for an App Store refund has to be pointed to Apple. On Google Play, you can refund them yourself.

**Done when:** you can say, for each store, who a customer should contact for a refund, and you have written that answer into your support macros.

## Step 2: List what you can and cannot do

| Action | App Store | Google Play |
|---|---|---|
| Issue a refund yourself | No | Yes |
| Share information before the decision | Yes, when Apple sends a `CONSUMPTION_REQUEST` and the customer has consented to you sharing their data | Yes, for chargebacks under developer review, through the Review Refund API |
| Override the store's decision | No | No |
| Revoke access after a refund | Yes, and you should | Yes, and you should |

> [!IMPORTANT]
> Sharing information is about accuracy, not winning. Both stores ask for facts such as whether the purchase was delivered and how much was used. Send what really happened. Guide 03 and guide 04 cover this in detail.

**Done when:** your team knows that Apple refunds cannot be issued or blocked by you, and that Google refunds can be issued by you.

## Step 3: Learn how you find out

Refunds do not show up inside your app. You find out through notifications, APIs and reports.

| Signal | App Store | Google Play |
|---|---|---|
| **Real time** | App Store Server Notifications V2: `REFUND`, `REFUND_DECLINED`, `REFUND_REVERSED`, `CONSUMPTION_REQUEST` | Real-time developer notifications (RTDN), including voided purchase and pending refund review notifications |
| **Catch-up** | Apple's Get Notification History endpoint (past 180 days in production) | Voided Purchases API (past 30 days) |
| **Reports** | Sales and Trends shows refunds as negative Units and Customer Price rows (Pacific Time) | Estimated sales and earnings reports (UTC) |

Two details trip people up:

- **Time zones differ.** Apple's downloaded Sales and Trends reports use Pacific Time. Google Play reports use UTC. A refund near midnight can land on different days in each.
- **Estimated vs financial.** Apple Sales and Trends and Google estimated sales are for spotting trends. Apple financial reports and Google earnings reports are for accounting. Do not reconcile your books against an estimate.

**Done when:** you know which signal you will use for each store. Guide 02 shows how to set them up.

## Step 4: Know what a refund carries with it

A refund notification tells you more than "money back". On the App Store, the refunded transaction carries a `revocationDate` and a `revocationReason`:

| `revocationReason` | Meaning (from Apple's docs) |
|:---:|---|
| `0` | Refunded for other reasons, for example an accidental purchase |
| `1` | Refunded because of an actual or perceived issue within your app |
| `2` | Refunded because the customer upgraded to a subscription bundle that includes this product |

> [!WARNING]
> Value `2` is not a customer refund request. Apple replaces the transaction with a new one for the bundle and the customer keeps access. Do not count it as a refund or cut off access.

On Google Play, voided purchases carry a `voidedSource` (user, developer or Google) and a `voidedReason` (for example remorse, not received, accidental purchase, fraud, chargeback). Guide 04 lists every value.

**Done when:** your refund log has a column for the store's reason code, separate from any reason you learn from support.

## Step 5: Work out what a refund costs you

A refund costs more than the price on the receipt. Count these four things:

1. **Lost proceeds.** The money you would have kept after the store's commission. On the App Store the standard commission is 30%, or 15% in the App Store Small Business Program and on auto-renewable subscriptions after one year of paid service. Google Play changed its fee structure in 2026, so check your current rate in Play Console.
2. **Chargeback costs (Google Play).** For orders placed after August 3, 2026, Google says the developer is responsible for the purchase price less Play's service fee, plus the associated chargeback fees from the financial institution. Google covers the service fee.
3. **Value already delivered.** Content consumed, server costs, paid features used.
4. **Your time.** Support replies, investigation, fixing access.

Write the result as "cost per refund" and multiply it by your monthly count.

**Done when:** you have one number per store for the average cost of a refund last month.

## Step 6: Write your one-page refund map

Put Steps 1 to 5 on one page: where customers ask, who decides, what you can do, how you find out, what it costs. Pin it next to your support macros.

**Done when:** a new support teammate can answer "can we refund this?" for either store without asking you.

## Worked example

Example Studio sells "Example App Pro" monthly for $9.99 on both stores. Example Studio is in the App Store Small Business Program. Prices are tax-excluded to keep the math simple, and the Google figures come from the studio's invented earnings report.

| Line | App Store refund | Google Play chargeback (order after Aug 3, 2026) |
|---|---:|---:|
| Price | $9.99 | $9.99 |
| Commission or service fee | 15% × $9.99 = $1.50 | $1.49 (as shown in the invented report) |
| Proceeds lost | $9.99 - $1.50 = $8.49 | $9.99 - $1.49 = $8.50 |
| Chargeback fee from the financial institution | $0.00 | $15.00 (invented) |
| Support time (20 min at an invented $30/hour) | $10.00 | $10.00 |
| **Total cost of this refund** | **$18.49** | **$33.50** |

Check the math: $8.49 + $0.00 + $10.00 = $18.49. And $8.50 + $15.00 + $10.00 = $33.50.

The chargeback costs almost twice as much, mostly because of the fee. Guide 04 shows how to answer chargeback reviews.

## Try it yourself

Example Studio also sells a $4.99 one-time "Theme Pack" on the App Store. It is not a subscription, so the 15% Small Business Program rate applies. Last month 12 Theme Packs were refunded and each took 10 minutes of support at $30/hour. What did those refunds cost in total?

<details>
<summary><strong>Show the answer</strong></summary>

Commission: 15% × $4.99 = $0.75 (rounded). Proceeds lost per refund: $4.99 - $0.75 = $4.24.

Support per refund: 10 min = 1/6 hour × $30 = $5.00.

Cost per refund: $4.24 + $5.00 = $9.24.

Total: 12 × $9.24 = **$110.88**.

</details>

## Common mistakes

- **Promising a customer an App Store refund.** You cannot issue one. Fix: point them to Apple's refund request page or show the in-app refund request sheet.
- **Treating every revocation as a refund.** Apple's `revocationReason` `2` is a bundle upgrade. Fix: check the reason code before counting or revoking.
- **Reconciling money against estimated reports.** Fix: use Apple financial reports and Google earnings reports for accounting.
- **Ignoring time zones.** Fix: store every event in UTC and note that Apple's downloaded reports use Pacific Time.
- **Counting only the price.** Fix: add chargeback fees and support time to get the real cost.

## Checklist

- [ ] Support macros tell customers where to ask for a refund on each store
- [ ] The team knows you cannot issue or block an App Store refund
- [ ] You have chosen a real-time signal and a catch-up signal for each store
- [ ] Your refund log separates the store's reason code from support's reason
- [ ] You know your average cost per refund for each store
- [ ] Your one-page refund map is pinned where support can find it

## Official sources

- Apple: [App Store Server API](https://developer.apple.com/documentation/appstoreserverapi)
- Apple: [notificationType](https://developer.apple.com/documentation/appstoreservernotifications/notificationtype)
- Apple: [revocationReason](https://developer.apple.com/documentation/appstoreserverapi/revocationreason)
- Apple: [Get Notification History](https://developer.apple.com/documentation/appstoreserverapi/get-notification-history)
- Apple: [Support customers and handle refunds (WWDC21)](https://developer.apple.com/videos/play/wwdc2021/10175/)
- Google: [Manage subscriptions and one-time purchases](https://developer.android.com/google/play/billing/manage-purchases)
- Google: [Voided Purchases API](https://developers.google.com/android-publisher/voided-purchases)
- Google: [Updates to refund protection and chargeback cost responsibility](https://support.google.com/googleplay/android-developer/answer/17068375)

---

[All tutorials](README.md) · [Next: How to monitor mobile app refunds →](02-monitor-mobile-app-refunds.md)

<sub>Want this done automatically? Refund Sensor handles the Apple side for you: it answers Apple refund requests inside Apple's response window (about 12 hours) and tracks every outcome against the original order. [Start free](https://refundsensor.com/?utm_source=github&utm_medium=docs&utm_campaign=refund-sensor-tutorials), no credit card required.</sub>
