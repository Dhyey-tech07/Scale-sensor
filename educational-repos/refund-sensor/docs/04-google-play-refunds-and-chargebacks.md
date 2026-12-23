# Google Play refunds, voided purchases and chargeback reviews

**By the end you will be able to issue Google Play refunds correctly, catch every voided purchase, and answer chargeback reviews within 24 hours with accurate evidence.**

**Time:** 20 min · **Level:** Intermediate · **You need:** Play Console access, a service account for the Google Play Developer API, RTDN set up (guide 02) · **Last reviewed:** December 2026

## What you will learn

- How a Google Play purchase gets voided, and how to read the reason codes
- How to refund from Play Console or the API without losing track of it
- How to poll the Voided Purchases API so nothing is missed
- How to answer a pending refund review with `orders.reviewrefund`
- What the August 3, 2026 chargeback cost change means for you

## The flow

```mermaid
flowchart LR
    A["Customer"] -->|"Asks Google"| B["Play refund"]
    A -->|"Asks you"| C["Your refund"]
    A -->|"Asks their bank"| D["Chargeback"]
    D --> E["Pending refund<br/>review RTDN"]
    E --> F["You answer within<br/>24 hours"]
    F --> G["Google decides<br/>and disputes"]
    B --> H["Voided purchase"]
    C --> H
    G --> H
    H --> I["Revoke access<br/>and log it"]
```

## Step 1: Learn the reason codes

Every voided purchase carries who started it (`voidedSource`) and why (`voidedReason`). Add both to your [refund log](../templates/refund-log-template.csv).

| `voidedSource` | Meaning |
|:---:|---|
| 0 | User |
| 1 | Developer |
| 2 | Google |

| `voidedReason` | Meaning |
|:---:|---|
| 0 | Other |
| 1 | Remorse |
| 2 | Not_received |
| 3 | Defective |
| 4 | Accidental_purchase |
| 5 | Fraud |
| 6 | Friendly_fraud |
| 7 | Chargeback |
| 8 | Unacknowledged_purchase |

Reason 8 deserves attention: Google refunds a purchase automatically if your app does not acknowledge it within three days. Those refunds are a bug in your purchase flow, not a customer decision.

**Done when:** your log stores the numeric codes and a readable label next to them.

## Step 2: Refund from Play Console or the API

Unlike the App Store, you can refund Google Play orders yourself.

- **Play Console:** find the order in Play Console and refund it there. Decide at the same time whether the customer should also lose access.
- **`orders.refund`:** full refunds for any order within three years of purchase. It takes a `revoke` parameter that decides whether access is removed too.
- **`purchases.subscriptionsv2.revoke`:** ends a subscription with a `fullRefund` or a `proratedRefund` for the current period.

> [!NOTE]
> A refund you issue only appears in the Voided Purchases API when you also revoke access. If you refund without revoking, write the row in your log yourself at the moment you refund, or it will be missing from your numbers.

Give support a short rule for when to refund directly. For example: refund at once if your logs show the purchase was never delivered.

**Done when:** every refund your team issues creates a log row with `voidedSource` 1 (developer).

## Step 3: Poll the Voided Purchases API every day

RTDN tells you about voids in real time. The Voided Purchases API is your safety net.

| Setting | What to use | Why |
|---|---|---|
| `type` | `1` | Includes subscriptions as well as one-time purchases (`0`, the default, returns one-time purchases only) |
| Identify rows by | `orderId` | Several subscription orders can share one `purchaseToken` |
| `startTime` | Your last successful run | The API only returns purchases voided in the past 30 days |
| Paging | Pass `nextPageToken` as `token` | Results come in pages, 1,000 by default |
| Quota | Stay well below it | 6,000 queries per day and 30 queries in any 30-second period, per app |

Results are filtered by when the API recorded the void, not by `voidedTimeMillis`. Use `voidedTimeMillis` for your log date and the API's window for your polling.

**Done when:** a daily job runs, de-duplicates by `orderId` and writes new voids to the log.

## Step 4: Catch pending refund review notifications

When a customer starts a chargeback with their bank and Google needs your input, Google sends a `pendingRefundReviewNotification` through RTDN. Google's docs say pending reviews support only chargebacks as the refund reason.

The notification gives you what you need to answer, including a `pendingRefundToken`. Route it to a queue that someone or something works through quickly, because the clock starts when it arrives.

> [!WARNING]
> You have 24 hours from receiving the notification. And Google records only your **first** `reviewrefund` call for a notification. Later calls are ignored, even though they still return OK. Get it right the first time.

**Done when:** a test chargeback creates an item in your review queue with a 24-hour deadline.

## Step 5: Answer with accurate evidence

Call `POST .../applications/{packageName}/orders/{orderId}:reviewrefund`. The body:

| Field | Required | What to send |
|---|:---:|---|
| `pendingRefundToken` | Yes | The token from the notification |
| `sampleContentProvided` | Yes | `true` if you offered a free sample, trial, or information about the functionality before purchase |
| `refundPreference` | Yes | `APPROVE`, `DECLINE` or `NEUTRAL` |
| `consumptionPercentageMilliunits` | No | How much was used, 0 to 100,000 (45.2% = `45200`) |
| `consumptionUsageEvents` | No | Up to 1,000 usage events: time, description, and optionally account ID, IP address and coarse location |

How to keep it honest:

1. **Use your records only.** Every usage event should match a row in your logs with the same timestamp.
2. **Prefer `APPROVE` when the facts support it.** If the item never arrived, say so.
3. **Use `NEUTRAL` when you do not know.** It is better than a guess.
4. **Share only data you are allowed to share.** Before sending IP addresses or location, check your privacy policy and the laws where you sell.
5. **Keep descriptions factual.** `consumptionItemDescription` allows up to 5,000 characters. "Lesson 4 opened, 18 minutes" is better than an argument.

> [!IMPORTANT]
> Evidence helps Google identify and contest illegitimate chargebacks. Inaccurate evidence undermines that and is a policy risk. Send what happened, nothing more.

**Done when:** your response is built from logged facts, and a copy of exactly what you sent is stored with the review.

## Step 6: Understand the cost change

Google says that for orders placed **after August 3, 2026**, chargeback costs are shared:

- **You pay:** the purchase price less Play's service fee, plus the associated chargeback fees from the financial institution.
- **Google pays:** the service fee for that transaction.

Google Play changed its service fee structure in 2026, so check your current rate in Play Console and Google's fee pages rather than assuming one.

**Done when:** your monthly report shows chargeback count and chargeback cost as separate lines.

## Step 7: Record the outcome

Track each review: the date received, the date you responded, what you sent, and what happened. If the purchase is voided, it arrives as a voided purchase with reason 7 (chargeback). Keep the row open until you see that, or until your weekly review decides it is settled. Google's docs also describe how to test user-initiated chargebacks with test purchases, so test the whole path before a real one arrives.

**Done when:** every chargeback review in the last month has a sent copy and an outcome.

## Worked example

Example Studio had 8 chargebacks in November 2026 on a $19.99 order. The invented earnings report shows $17.00 net per order after the service fee. The invented bank fee is $15.00 per chargeback.

| Line | Math | Result |
|---|---|---:|
| Cost per chargeback | $17.00 + $15.00 | $32.00 |
| All 8 lost | 8 × $32.00 | $256.00 |
| 3 contested successfully with accurate usage evidence (invented outcome) | 5 × $32.00 | $160.00 |
| Saved | $256.00 - $160.00 | $96.00 |

The saving comes from answering every review on time with real usage logs. It would vanish if Google stopped trusting the evidence.

## Try it yourself

A chargeback review arrives for "Example Course Pack". Your logs show the pack was delivered, the customer completed 12 of 40 lessons, and the first lesson is free to preview before purchase. Your written policy says "delivered and partly used: NEUTRAL". What do you send for `sampleContentProvided`, `refundPreference` and `consumptionPercentageMilliunits`?

<details>
<summary><strong>Show the answer</strong></summary>

- `sampleContentProvided`: `true` (a free preview lesson was available before purchase)
- `refundPreference`: `NEUTRAL` (your policy for delivered and partly used)
- `consumptionPercentageMilliunits`: 12 ÷ 40 = 0.30, and 0.30 × 100,000 = `30000`

Add one usage event per completed lesson, with the real timestamps from your logs.

</details>

## Common mistakes

- **Refunding without logging.** Fix: log every refund you issue, especially when you do not revoke.
- **Polling without `type=1`.** Fix: include subscriptions and key rows by `orderId`.
- **Missing the 24-hour window.** Fix: alert on any pending review older than 12 hours.
- **Sending a rushed first answer.** Fix: Google keeps only the first call, so validate the body before sending.
- **Ignoring reason 8.** Fix: acknowledge purchases within three days.

## Checklist

- [ ] Reason codes are stored with readable labels
- [ ] Every refund your team issues creates a log row
- [ ] The Voided Purchases API is polled daily with `type=1`
- [ ] Pending refund reviews land in a queue with a 24-hour deadline
- [ ] Responses use logged facts only, and a copy is stored
- [ ] Chargeback cost is reported separately each month

## Official sources

- Google: [Help Google dispute chargebacks](https://developer.android.com/google/play/billing/provide-refund-and-chargeback-suggestions)
- Google: [orders.reviewrefund reference](https://developers.google.com/android-publisher/api-ref/rest/v3/orders/reviewrefund)
- Google: [Real-time developer notifications reference](https://developer.android.com/google/play/billing/rtdn-reference)
- Google: [Voided Purchases API](https://developers.google.com/android-publisher/voided-purchases)
- Google: [purchases.voidedpurchases reference](https://developers.google.com/android-publisher/api-ref/rest/v3/purchases.voidedpurchases)
- Google: [Manage subscriptions and one-time purchases](https://developer.android.com/google/play/billing/manage-purchases)
- Google: [Integrate the Google Play Billing Library](https://developer.android.com/google/play/billing/integrate)
- Google: [Updates to refund protection and chargeback cost responsibility](https://support.google.com/googleplay/android-developer/answer/17068375)

---

[← Previous: How to respond to Apple consumption requests correctly](03-respond-to-apple-consumption-requests.md) · [All tutorials](README.md) · [Next: How to measure and reduce your refund rate →](05-measure-and-reduce-refund-rate.md)

<sub>Want this done automatically? Refund Sensor handles the Apple side for you: it answers Apple refund requests inside Apple's response window (about 12 hours) and tracks every outcome against the original order. [Start free](https://refundsensor.com/?utm_source=github&utm_medium=docs&utm_campaign=refund-sensor-tutorials), no credit card required.</sub>
