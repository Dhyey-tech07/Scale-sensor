# How to respond to Apple consumption requests correctly

**By the end you will have a consent-first process that answers Apple's `CONSUMPTION_REQUEST` within 12 hours, with accurate data from your own records, and a log of what you sent and how Apple decided.**

**Time:** 20 min · **Level:** Intermediate · **You need:** App Store Server Notifications V2 working (guide 02), App Store Server API keys, your purchase and usage records · **Last reviewed:** December 2026

## What you will learn

- What a consumption request is, and what it is not
- Why customer consent comes first, and what "consent" has to mean
- How to fill each field from real records
- How to log what you sent and match it to Apple's final decision

## The flow

```mermaid
flowchart LR
    A["CONSUMPTION_REQUEST<br/>arrives"] --> B["Verify and<br/>save it"]
    B --> C{"Real customer<br/>consent on record?"}
    C -->|No| D["Do not respond.<br/>Log 'no consent'"]
    C -->|Yes| E["Build fields from<br/>your records"]
    E --> F["Send within<br/>12 hours"]
    F --> G["Log what you sent<br/>and the status"]
    G --> H["REFUND or<br/>REFUND_DECLINED"]
    D --> H
    H --> I["Record the outcome"]
```

## Step 1: Understand what the request is

When a customer asks Apple for a refund on an In-App Purchase, Apple can send your server a `CONSUMPTION_REQUEST` notification. Apple is asking whether you have information that helps it make a fair decision.

Four facts to keep in mind:

- **Apple decides.** Apple says it uses a variety of factors. Your data is one of them. The final outcome can differ from what you send.
- **Responding is optional.** Apple can approve or decline with or without your data.
- **You have 12 hours.** Apple's documentation says to respond within 12 hours of receiving the notification.
- **It covers all product types** on the current endpoint: consumable, non-consumable, non-renewing subscription and auto-renewable subscription. It does not support a subscription bundle or suite.

> [!NOTE]
> Apple's older Send Consumption Information V1 endpoint, with a longer field list, is now for purchases that use the Advanced Commerce API. Other In-App Purchases use the current Send Consumption Information endpoint, described below.

**Done when:** your team agrees that the goal is an accurate answer, not a declined refund.

## Step 2: Get real consent before you ever need it

This is the step most teams get wrong, so read it twice.

The request body has a `customerConsented` field. Apple's documentation is clear:

- Set it to `true` **only if the customer provided consent** to send Apple the consumption data related to their refund request.
- **If the customer did not consent, do not respond** to the `CONSUMPTION_REQUEST`.
- Apple's server rejects any request where `customerConsented` is not `true`, with an HTTP 400 error.

So there is no "send false" option. The only honest choices are: you have real consent and you send accurate data, or you do not have consent and you send nothing.

Apple also says that you, the developer, are solely responsible for obtaining valid consent, that the requirements vary under applicable law, and that valid consent is freely given, specific, informed and unambiguous. Apple notes opt-in is a higher standard than opt-out, and suggests telling customers clearly what data you will share with Apple and that they can withdraw consent at any time.

In practice:

1. Ask in the app, in plain words, with an explicit opt-in control (not a pre-ticked box).
2. Store a consent record per account: yes or no, the date, and the version of the wording shown.
3. Honour withdrawal immediately.
4. Check with your own legal adviser for the countries you sell in.

> [!WARNING]
> Never hard-code `customerConsented: true`, and never treat silence or a missing record as consent. Sending `true` without real consent misrepresents the customer's choice to Apple and is a policy and legal risk. A missing consent record always means "do not respond".

**Done when:** every account has a stored consent value, and your response code reads it instead of assuming it.

## Step 3: Build each field from your records

The current endpoint is `PUT https://api.storekit.apple.com/inApps/v2/transactions/consumption/{transactionId}` (sandbox: `api.storekit-sandbox.apple.com`). The `transactionId` comes from the notification. Authenticate with the same signed JWT you use for other App Store Server API calls.

The request body (`ConsumptionRequest`) has five fields:

| Field | What it means | Where the value should come from |
|---|---|---|
| `customerConsented` | The customer consented to share this data | Your stored consent record. Only ever `true`, and only if that record says yes |
| `deliveryStatus` | Whether you delivered a working purchase: `DELIVERED`, `UNDELIVERED_QUALITY_ISSUE`, `UNDELIVERED_WRONG_ITEM`, `UNDELIVERED_SERVER_OUTAGE`, `UNDELIVERED_OTHER` | Your fulfilment logs |
| `consumptionPercentage` | How much was consumed, in milliunits (100% = `100000`) | Your usage records. Leave it out for auto-renewable subscriptions (Apple calculates it from elapsed time). Must be `0` if not delivered |
| `sampleContentProvided` | You offered a free sample, a trial, or information about how the content works before purchase | Your product setup (trial offered, preview shown) |
| `refundPreference` | Optional: `DECLINE`, `GRANT_FULL` or `GRANT_PRORATED` | A written policy, applied the same way every time |

Rules from Apple's docs that cause errors if ignored:

- If `deliveryStatus` is not `DELIVERED`, `consumptionPercentage` must be `0`.
- Do not include `consumptionPercentage` for an auto-renewable subscription.
- If you choose `GRANT_PRORATED` for a consumable, non-consumable or non-renewing subscription, the percentage must be greater than `0` and less than `100000`.

**Done when:** you can point to the record behind every value you send.

## Step 4: Write a fair refund preference policy

`refundPreference` is optional and is, in Apple's words, your preference "based on your operational logic". Write it down so it is consistent and defensible. A fair starting policy:

| Situation in your records | Preference |
|---|---|
| Not delivered, or delivered broken | `GRANT_FULL` |
| Delivered and partly used (not a subscription) | `GRANT_PRORATED` with the real percentage |
| Delivered and fully used | `DECLINE` |
| You are not sure | Leave `refundPreference` out |

> [!IMPORTANT]
> Accuracy beats tactics. If your own logs show the purchase never arrived, say so and prefer a full refund. Teams that always send `DECLINE` lose credibility and ignore the real product problem behind the request.

**Done when:** the policy is in your repository and the code follows it.

## Step 5: Send on time and record what you sent

Respond within 12 hours. Process requests as they arrive rather than in a nightly batch. Then log every request in a consumption request table, linked to your [refund log](../templates/refund-log-template.csv) by transaction ID:

| Column | Example |
|---|---|
| `transaction_id` | `2000000000000001` |
| `received_at_utc` | 2026-11-10 08:14 |
| `consent_on_record` | yes / no |
| `responded` | yes / no |
| `sent_at_utc` | 2026-11-10 08:15 |
| `fields_sent` | `DELIVERED`, 30000, true, `GRANT_PRORATED` |
| `http_status` | 202 |
| `outcome` | refund / declined / pending |

Log the "no consent, not sent" rows too. They are part of the picture.

**Done when:** every request in the last week has a row, including the ones you did not answer.

## Step 6: Match the outcome

Apple's final answer arrives as `REFUND` or `REFUND_DECLINED` for the same transaction. Update the row's `outcome`. Later, a `REFUND_REVERSED` may arrive: record it, restore access (guide 02).

Review outcomes monthly. A pattern of refunds marked `UNDELIVERED_SERVER_OUTAGE` is a reliability problem to fix, not a refund problem.

**Done when:** no row stays `pending` for more than a few days without a reason.

## Worked example

Example Studio sells a $4.99 "500 Gems" consumable and a monthly subscription. Three requests arrive on one day:

| Request | Records show | Consent | What is sent |
|---|---|---|---|
| A | 500 Gems delivered, 150 spent | Yes | `DELIVERED`, `consumptionPercentage` 150 ÷ 500 = 30% = `30000`, `sampleContentProvided` false, `GRANT_PRORATED` |
| B | Gems never credited (server error in logs) | Yes | `UNDELIVERED_SERVER_OUTAGE`, `consumptionPercentage` `0`, `sampleContentProvided` false, `GRANT_FULL` |
| C | Subscription, used daily | No record | Nothing. Logged as "no consent" |

Check A: 150 ÷ 500 = 0.30, and 0.30 × 100000 = 30000 milliunits.

Request C may still be declined or approved by Apple. That is Apple's call.

## Try it yourself

A customer bought 1,200 coins and spent 846 of them. Delivery worked. Your records show they opted in to data sharing last month and withdrew that consent yesterday. What do you send?

<details>
<summary><strong>Show the answer</strong></summary>

**Nothing.** The customer withdrew consent, so there is no valid consent on record. Do not respond, and log the request as "no consent".

If consent were still in place, the percentage would be 846 ÷ 1,200 = 0.705, and 0.705 × 100000 = `70500` milliunits, with `deliveryStatus` `DELIVERED`.

</details>

## Common mistakes

- **Always sending `customerConsented: true`.** Fix: read the stored consent record. No record means no response.
- **Guessing consumption.** Fix: use usage logs. If you have no logs for a product, add them before you answer requests for it.
- **Sending a percentage for subscriptions.** Fix: omit `consumptionPercentage` for auto-renewable subscriptions.
- **Answering after 12 hours.** Fix: process on arrival, and alert when a request is more than a few hours old.
- **Never checking outcomes.** Fix: match every request to `REFUND` or `REFUND_DECLINED`.

## Checklist

- [ ] Consent is collected with an explicit opt-in and stored per account
- [ ] Withdrawn or missing consent means no response
- [ ] Every field comes from a real record
- [ ] A written refund preference policy exists
- [ ] Requests are answered within 12 hours
- [ ] Every request and its outcome is logged

## Official sources

- Apple: [Send Consumption Information](https://developer.apple.com/documentation/appstoreserverapi/send-consumption-information)
- Apple: [ConsumptionRequest](https://developer.apple.com/documentation/appstoreserverapi/consumptionrequest)
- Apple: [customerConsented](https://developer.apple.com/documentation/appstoreserverapi/customerconsented)
- Apple: [Send Consumption Information V1](https://developer.apple.com/documentation/appstoreserverapi/send-consumption-information-v1)
- Apple: [notificationType](https://developer.apple.com/documentation/appstoreservernotifications/notificationtype)
- Apple: [Support customers and handle refunds (WWDC21)](https://developer.apple.com/videos/play/wwdc2021/10175/)

---

[← Previous: How to monitor mobile app refunds](02-monitor-mobile-app-refunds.md) · [All tutorials](README.md) · [Next: Google Play refunds, voided purchases and chargeback reviews →](04-google-play-refunds-and-chargebacks.md)

<sub>Want this done automatically? Refund Sensor handles the Apple side for you: it answers Apple refund requests inside Apple's response window (about 12 hours) and tracks every outcome against the original order. [Start free](https://refundsensor.com/?utm_source=github&utm_medium=docs&utm_campaign=refund-sensor-tutorials), no credit card required.</sub>
