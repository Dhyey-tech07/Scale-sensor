# How to monitor mobile app refunds

**By the end you will have store notifications flowing into a refund log, access revoked automatically on refunds, reversals handled, and a 15-minute weekly review on your calendar.**

**Time:** 20 min to read, a few hours to build · **Level:** Intermediate · **You need:** a backend server you control, App Store Connect and/or Play Console access, a spreadsheet · **Last reviewed:** December 2026

## What you will build

- An endpoint that receives App Store Server Notifications V2 and Google real-time developer notifications (RTDN)
- A daily catch-up job using Apple's notification history and Google's Voided Purchases API
- A refund log with one row per refund event
- Automatic access changes on refunds and on Apple refund reversals
- A weekly review routine

## The monitoring pipeline

```mermaid
flowchart LR
    A["Apple<br/>Server Notifications V2"] --> C["Your endpoint"]
    B["Google RTDN<br/>via Pub/Sub"] --> C
    C --> D["Verify, then<br/>save raw event"]
    D --> E{"Seen this<br/>event ID?"}
    E -->|Yes| F["Ignore"]
    E -->|No| G["Update access"]
    G --> H["Add row to<br/>refund log"]
    I["Daily catch-up job"] --> D
    H --> J["Weekly review"]
```

## Step 1: Turn on App Store Server Notifications V2

In App Store Connect, find the App Store Server Notifications section for your app. Set a **production URL** and a **sandbox URL**, and choose **Version 2**.

Why both: sandbox lets you test refunds without real money, and keeping the URLs separate stops test refunds from polluting your numbers.

Apple sends a signed payload (`signedPayload`). Never trust it before you verify the signature. Use Apple's official App Store Server Library, which verifies the signature chain and decodes the payload for you. The refund-related types are:

| `notificationType` | What happened | What you do |
|---|---|---|
| `CONSUMPTION_REQUEST` | A customer asked for a refund and Apple is asking for consumption data | Respond within 12 hours if the customer consented (guide 03) |
| `REFUND` | Apple refunded the transaction | Revoke access, log the refund |
| `REFUND_DECLINED` | Apple declined the refund | Log the outcome, no access change |
| `REFUND_REVERSED` | Apple reversed a refund it granted, because of a dispute the customer raised | Restore access, mark the refund reversed |

**Done when:** a sandbox purchase in your test build produces a notification that your server verifies and decodes.

## Step 2: Turn on Google Play real-time developer notifications

RTDN messages arrive through Google Cloud Pub/Sub. In Play Console, open the monetization setup for your app, enter your Pub/Sub topic, and choose to receive notifications for subscriptions, voided purchases and all one-time products.

The two notification fields that matter for refunds:

| RTDN field | When it arrives | What you do |
|---|---|---|
| `voidedPurchaseNotification` | A purchase was voided (refund, chargeback, cancellation, or revocation) | Revoke access, log the refund |
| `pendingRefundReviewNotification` | A chargeback needs your review | Respond within 24 hours via `orders.reviewrefund` (guide 04) |

A voided purchase notification includes the `purchaseToken`, the `orderId`, the `productType` and a `refundType` (full, or quantity-based partial).

**Done when:** Play Console's test notification reaches your endpoint, and a refunded test purchase produces a voided purchase notification.

## Step 3: Save first, process second, ignore duplicates

Stores retry notifications they think you missed. Follow this order every time:

1. Verify the message (Apple signature, or your Pub/Sub push authentication).
2. Save the raw message with the time you received it.
3. Check its unique ID. Apple notifications carry a `notificationUUID`. For Google, use the Pub/Sub message ID.
4. If the ID is new, process it. If you have seen it, stop.
5. Reply with a success status quickly, and do slow work afterwards.

> [!TIP]
> Saving the raw event before processing means a bug in your code never loses a refund. Fix the bug, then replay the saved events.

**Done when:** sending the same test notification twice creates exactly one log row.

## Step 4: Add a daily catch-up job

Notifications can be missed if your server is down. A daily job closes the gap:

- **Apple:** call the Get Notification History endpoint for the last day or two. History is available for the past 180 days in production and 30 days in sandbox.
- **Google:** call the Voided Purchases API. It only returns purchases voided in the past 30 days. Set `type=1` to include subscriptions, and identify rows by `orderId`, because several subscription orders can share one `purchaseToken`. The quota is 6,000 queries per day and 30 queries in any 30-second period, per app.

Run every result through the same Step 3 path so duplicates are ignored.

> [!NOTE]
> A refund you issue on Google Play only appears in the Voided Purchases API if you also revoke access. Log your own refunds when you issue them.

**Done when:** you stop your endpoint for an hour, refund a test purchase, and the catch-up job still logs it.

## Step 5: Keep a refund log

Copy the [refund log template](../templates/refund-log-template.csv). One row per refund event, never edited away. Its columns:

| Column | Example |
|---|---|
| `date` | 2026-11-04 (the day the refund happened, in UTC) |
| `store` | App Store / Google Play |
| `order_id` | Apple transaction ID `2000000000000001` or Google order ID `GPA.0000-0000-0000-00001` |
| `original_purchase_date` | 2026-11-01 |
| `product` / `product_type` | Pro monthly / Subscription |
| `country` / `currency` | DE / EUR |
| `amount_refunded` | 9.99 |
| `reason` | Apple `revocationReason`, Google `voidedReason`, or what support learned |
| `outcome` | Refund approved / Declined / Reversed / Voided |
| `access_revoked` | Yes / No |
| `notes` | Anything else, such as "sandbox" or a link to the support ticket |

Keep sandbox rows out of your reports, or in a separate file.

**Done when:** last week's refunds are in the log and you can filter them by store and product.

## Step 6: Revoke and restore access

A refunded customer who keeps premium features costs you twice. Tie access changes to the log:

- On Apple `REFUND` or a Google voided purchase: remove the entitlement for that transaction or order.
- On Apple `REFUND_REVERSED`: restore the entitlement and add a `reversed` row that points to the original refund. Do not delete the original row, because you want to see both events.
- Skip Apple transactions whose `revocationReason` is `2`. That is a bundle upgrade, and the customer keeps access through the new transaction.

> [!WARNING]
> Forgetting reversals keeps your refund rate too high and locks out a customer who has paid. Test `REFUND_REVERSED` handling on purpose.

**Done when:** a sandbox refund removes access within minutes, and your code has a tested path that restores it.

## Step 7: Run a 15-minute weekly review

Use the [weekly refund review](../templates/weekly-refund-review.md). Same day, same order, every week:

1. Count refunds by store, product and country (5 min).
2. Compare the refund rate with last week and last month (3 min). Guide 05 defines the rate.
3. Read reasons and group them in the [refund reason tracker](../templates/refund-reason-tracker.csv) (4 min).
4. Look for repeat refunders and sudden spikes (2 min).
5. Pick one cause to fix and write it down (1 min).

**Done when:** you have run the review twice and written down one fix each time.

## Worked example

Example Studio's log for one week (production only):

| Day | Store | Event | Product | Amount |
|---|---|---|---|---:|
| Mon | Apple | refund | pro_monthly | $9.99 |
| Tue | Google | voided (remorse) | pro_monthly | $9.99 |
| Tue | Apple | declined | gems_500 | $4.99 |
| Wed | Apple | refund | gems_500 | $4.99 |
| Fri | Apple | reversed (Mon's refund) | pro_monthly | $9.99 |
| Sat | Google | voided (chargeback) | pro_yearly | $59.99 |

Net refunds: count the refund and voided rows, subtract reversals, ignore declines.

- Refund events: Mon, Tue, Wed, Sat = 4
- Reversals: 1
- Net refunds: 4 - 1 = **3**
- Gross refunded money: $9.99 + $9.99 + $4.99 + $59.99 = $84.96
- Net refunded money: $84.96 - $9.99 (the reversal) = **$74.97**

The declined request is not a refund, but it is still worth logging: it tells you a customer was unhappy.

## Try it yourself

A week's log shows: 7 Apple `REFUND`, 2 Apple `REFUND_DECLINED`, 1 Apple `REFUND_REVERSED`, 5 Google voided purchases, and 1 Apple `REFUND` with `revocationReason` `2`. Each Apple refund was $4.99 and each Google one $2.99. How many net refunds were there, and how much money?

<details>
<summary><strong>Show the answer</strong></summary>

Exclude the `revocationReason` `2` row (a bundle upgrade, not a refund) and the 2 declines.

Apple: 7 refunds - 1 reversal = 6 net. 6 × $4.99 = $29.94.

Google: 5 net. 5 × $2.99 = $14.95.

Total: 6 + 5 = **11 net refunds**, $29.94 + $14.95 = **$44.89**.

</details>

## Common mistakes

- **Trusting unsigned payloads.** Fix: verify every Apple notification with the App Store Server Library before using it.
- **Relying on notifications alone.** Fix: add the daily catch-up job.
- **Mixing sandbox and production.** Fix: separate URLs and an `environment` column.
- **Deleting a refund row when it is reversed.** Fix: add a `reversed` row so the history stays complete.
- **Polling Voided Purchases without `type=1`.** Fix: include subscriptions and key rows by `orderId`.

## Checklist

- [ ] Apple notifications V2 are on for production and sandbox
- [ ] Google RTDN is connected, including voided purchases
- [ ] Every event is verified, saved raw and de-duplicated by ID
- [ ] A daily catch-up job covers both stores
- [ ] Refunds revoke access and Apple reversals restore it
- [ ] The weekly review is on the calendar

## Official sources

- Apple: [App Store Server API](https://developer.apple.com/documentation/appstoreserverapi)
- Apple: [notificationType](https://developer.apple.com/documentation/appstoreservernotifications/notificationtype)
- Apple: [Get Notification History](https://developer.apple.com/documentation/appstoreserverapi/get-notification-history)
- Apple: [Explore App Store server APIs for In-App Purchase (WWDC24)](https://developer.apple.com/videos/play/wwdc2024/10062/)
- Google: [Real-time developer notifications reference](https://developer.android.com/google/play/billing/rtdn-reference)
- Google: [Voided Purchases API](https://developers.google.com/android-publisher/voided-purchases)
- Google: [purchases.voidedpurchases reference](https://developers.google.com/android-publisher/api-ref/rest/v3/purchases.voidedpurchases)
- Google: [Manage subscriptions and one-time purchases](https://developer.android.com/google/play/billing/manage-purchases)

---

[← Previous: How app refunds work on the App Store and Google Play](01-how-app-refunds-work.md) · [All tutorials](README.md) · [Next: How to respond to Apple consumption requests correctly →](03-respond-to-apple-consumption-requests.md)

<sub>Want this done automatically? Refund Sensor handles the Apple side for you: it answers Apple refund requests inside Apple's response window (about 12 hours) and tracks every outcome against the original order. [Start free](https://refundsensor.com/?utm_source=github&utm_medium=docs&utm_campaign=refund-sensor-tutorials), no credit card required.</sub>
