# How to measure and reduce your refund rate

**By the end you will have one refund rate definition your whole team uses, an 8-week baseline, refunds grouped by cause, and one fix in progress for your biggest cause.**

**Time:** 15 min to read, 1 hour to set up · **Level:** Beginner · **You need:** a refund log (guide 02), your paid transaction counts from App Store Connect and Play Console, a spreadsheet · **Last reviewed:** December 2026

## What you will learn

- How to define your refund rate once and keep it stable
- When to use a count rate and when to use a money rate
- How to set a baseline so you can tell a real change from noise
- How to group refund reasons and fix the five most common causes

## The improvement loop

```mermaid
flowchart LR
    A["One definition"] --> B["Weekly rate"]
    B --> C["8-week<br/>baseline"]
    C --> D["Group reasons"]
    D --> E["Fix the<br/>biggest cause"]
    E --> F["Compare same-length<br/>periods"]
    F --> B
```

## Step 1: Write down one definition

Most refund rate arguments are really definition arguments. Pick one and write it at the top of your spreadsheet.

```text
Refund rate (count) = net refunds in the period ÷ paid transactions in the period
Net refunds         = refunds - reversals (Apple REFUND_REVERSED)
```

Decide each of these once:

| Question | Recommended answer | Why |
|---|---|---|
| Which date counts? | The day the refund happened | Matches how store reports show refunds |
| Which time zone? | UTC | Apple downloaded reports use Pacific Time and Google reports use UTC, so convert Apple to UTC |
| Which stores? | Both, and each store separately | Same stores in the top and bottom of the fraction |
| Sandbox? | Excluded | Test refunds are not real |
| Apple `revocationReason` 2? | Excluded | A bundle upgrade, not a refund |
| Declined requests? | Excluded from the rate, tracked separately | They are not refunds, but they signal unhappy customers |

**Done when:** the definition is written in your spreadsheet and your team has agreed to it.

## Step 2: Choose count or money, then stick with it

| Metric | Formula | Best for |
|---|---|---|
| Refund rate (count) | Net refunds ÷ Paid transactions | Product and support problems |
| Refund rate (money) | Net refunded amount ÷ Paid amount | Finance and forecasting |
| Refunds per 1,000 buyers | Net refunds ÷ Buyers × 1,000 | Explaining to a team |

The count rate and the money rate can move in different directions. A few yearly plan refunds can push the money rate up while the count rate stays flat. Convert both the refunded and the paid amounts with the same exchange rate rules.

> [!TIP]
> Report the count rate every week and the money rate every month. Mixing them in one chart makes trends meaningless.

**Done when:** your weekly sheet shows the count rate, and your monthly sheet shows both.

## Step 3: Build an 8-week baseline

One week tells you little. Calculate the rate for each of the last 8 weeks and average them. That is your baseline.

Then set your own alert rule, for example "investigate any week more than 1.5 times the baseline". This number is your choice, not a store rule. Pick one that would have flagged real problems in your past data.

If you sell on both stores, keep a baseline per store. Their customers, refund processes and reporting differ.

**Done when:** your sheet shows 8 weekly rates, the baseline and your alert threshold.

## Step 4: Group every refund by cause

You cannot fix "refunds". You can fix a cause. Use the [refund reason tracker](../templates/refund-reason-tracker.csv) and give each refund one group, using the best signal you have:

| Signal | Where it comes from |
|---|---|
| Apple `revocationReason` | `0` other (for example an accidental purchase), `1` an issue within your app |
| Google `voidedReason` | Remorse, not received, defective, accidental purchase, fraud, chargeback and more (guide 04) |
| Support tickets | What the customer told you |
| Your own logs | Failed deliveries, errors, renewal dates |

Suggested groups: unexpected renewal, accidental purchase, not delivered, could not cancel, no support answer, not as expected, fraud or abuse, unknown.

Apple's reason codes are coarse, so support tickets and your own logs often give the clearest answer. "Unknown" is fine. Just keep it below a third of the total, or you are guessing.

**Done when:** last month's refunds each have one group, and you can see the biggest group.

## Step 5: Fix the common causes

Most refunds are confusion, surprise or disappointment, not fraud. These are the usual causes and their fixes.

| Cause | Signs | Fix |
|---|---|---|
| **Unexpected renewals** | Refunds cluster a day or two after a trial converts or a plan renews | Show the price and renewal terms clearly before purchase. Remind people before a trial converts |
| **Accidental purchases** | Apple `revocationReason` 0, Google reason 4, games and kids' content | Add a clear confirmation step for paid actions |
| **Purchases not delivered** | Google reason 2 or 8, support tickets saying "I paid and got nothing" | Deliver instantly, make Restore Purchases easy to find, and acknowledge Google purchases within three days |
| **Hard to cancel** | Refund requests from people who say they tried to cancel | Link to subscription management inside your app |
| **Slow support** | Refunds after an unanswered ticket | Put a support contact in the app and reply fast |

> [!NOTE]
> On Google Play, refunding a clear "not delivered" case yourself is usually cheaper than waiting for a chargeback, which adds a fee for orders after August 3, 2026. On the App Store you cannot refund, but a fast reply that fixes the problem can stop the request from being made.

**Done when:** you have picked one cause, written its fix as a task, and set a date to check it.

## Step 6: Measure the fix fairly

Compare periods of the same length, with the same definition, before and after the fix. Four weeks before against four weeks after is a good default. Look at the rate for the cause you fixed as well as the total, because other causes move on their own.

Record the result in your [weekly refund review](../templates/weekly-refund-review.md), then pick the next cause.

**Done when:** you have a before and after number for your first fix.

## Worked example

Example Studio, both stores, four weeks in October 2026 (invented data):

| Measure | Value | Math |
|---|---:|---|
| Paid transactions | 2,400 | |
| Net refunds | 60 | |
| Refund rate (count) | 2.5% | 60 ÷ 2,400 = 0.025 |
| Paid amount | $21,000.00 | |
| Net refunded amount | $780.00 | |
| Refund rate (money) | 3.7% | 780 ÷ 21,000 = 0.0371 |
| Buyers | 1,900 | |
| Refunds per 1,000 buyers | 31.6 | 60 ÷ 1,900 × 1,000 = 31.58 |

The money rate is higher than the count rate because several refunds were yearly plans.

Reason groups: unexpected renewal 24, not delivered 12, accidental purchase 9, could not cancel 6, unknown 5, no support answer 4. Check: 24 + 12 + 9 + 6 + 5 + 4 = 60.

Unexpected renewals are the biggest group (24 ÷ 60 = 40%). Example Studio adds a reminder before trials convert. In the next four weeks: 2,500 paid transactions, 46 net refunds, of which 11 were unexpected renewals.

- New rate: 46 ÷ 2,500 = 0.0184 = **1.84%** (down from 2.5%)
- Unexpected renewal refunds: 24 to 11

## Try it yourself

In November, Example Studio had 1,250 paid transactions, 30 refunds and 3 Apple refund reversals. Groups: not delivered 11, accidental purchase 7, unexpected renewal 6, unknown 6 (all counted before reversals; the 3 reversals were all "unknown"). What is the net count rate, and which cause should they fix first?

<details>
<summary><strong>Show the answer</strong></summary>

Net refunds: 30 - 3 = 27. Rate: 27 ÷ 1,250 = 0.0216 = **2.16%**.

After removing the 3 reversals from "unknown", groups are: not delivered 11, accidental purchase 7, unexpected renewal 6, unknown 3. Check: 11 + 7 + 6 + 3 = 27.

Fix **not delivered** first (11 of 27, about 41%). Check delivery errors, Restore Purchases, and Google acknowledgement within three days.

</details>

## Common mistakes

- **Changing the definition every month.** Fix: write it down once and only change it with a note and a recalculated history.
- **Forgetting reversals.** Fix: subtract Apple `REFUND_REVERSED` events from refunds.
- **Mixing time zones.** Fix: convert everything to UTC.
- **Reacting to one bad week.** Fix: compare against the 8-week baseline.
- **Fixing everything at once.** Fix: one cause at a time, so you can see what worked.

## Checklist

- [ ] The refund rate definition is written at the top of your sheet
- [ ] Count rate weekly, money rate monthly
- [ ] An 8-week baseline and an alert threshold exist per store
- [ ] Every refund has one reason group
- [ ] One fix is in progress with a check date
- [ ] Before and after results are recorded

## Official sources

- Apple: [revocationReason](https://developer.apple.com/documentation/appstoreserverapi/revocationreason)
- Apple: [notificationType](https://developer.apple.com/documentation/appstoreservernotifications/notificationtype)
- Apple: [Support customers and handle refunds (WWDC21)](https://developer.apple.com/videos/play/wwdc2021/10175/)
- Google: [purchases.voidedpurchases reference](https://developers.google.com/android-publisher/api-ref/rest/v3/purchases.voidedpurchases)
- Google: [Integrate the Google Play Billing Library](https://developer.android.com/google/play/billing/integrate)
- Google: [Fight fraud and abuse](https://developer.android.com/google/play/billing/security)
- Google: [Updates to refund protection and chargeback cost responsibility](https://support.google.com/googleplay/android-developer/answer/17068375)

---

[← Previous: Google Play refunds, voided purchases and chargeback reviews](04-google-play-refunds-and-chargebacks.md) · [All tutorials](README.md)

<sub>Want this done automatically? Refund Sensor handles the Apple side for you: it answers Apple refund requests inside Apple's response window (about 12 hours) and tracks every outcome against the original order. [Start free](https://refundsensor.com/?utm_source=github&utm_medium=docs&utm_campaign=refund-sensor-tutorials), no credit card required.</sub>
