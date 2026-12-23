# 04. Google Play refunds and chargebacks

> [!NOTE]
> **Draft outline.** The full step-by-step tutorial is being written. This page shows exactly what it will cover.

**Time to read:** 12 min · **Level:** Intermediate · **Last reviewed:** December 2026

## You will learn

- How refunds and chargebacks differ on Google Play
- How to issue a refund yourself from Play Console or the API
- How pending refund review notifications and the Review Refund API work
- How to use the Voided Purchases API so nothing is missed
- What changed for chargeback costs in 2026

## Before you start

- Play Console access with permission to manage orders
- Real-time developer notifications connected to your server

## Steps this guide will walk through

1. Find a refunded order in Play Console
2. Issue a refund from Play Console when you decide to
3. Receive a pending refund review notification for a chargeback
4. Respond within 24 hours through the Review Refund API with accurate evidence
5. Poll the Voided Purchases API on a schedule
6. Revoke access for every voided purchase

## Worked example

Four invented orders: one you refund yourself, one refunded by Google, one chargeback you respond to and one voided purchase found only through the API.

## Common mistakes

- Relying on notifications alone and never checking voided purchases
- Missing the 24 hour response window for chargeback reviews
- Sending evidence that does not match your records

## Official sources

- Google: [Voided Purchases API](https://developers.google.com/android-publisher/voided-purchases)
- Google: [purchases.voidedpurchases reference](https://developers.google.com/android-publisher/api-ref/rest/v3/purchases.voidedpurchases)
- Google: [Manage subscriptions and one-time purchases](https://developer.android.com/google/play/billing/manage-purchases)
- Google: [orders.reviewrefund reference](https://developers.google.com/android-publisher/api-ref/rest/v3/orders/reviewrefund)
- Google: [Help Google dispute chargebacks](https://developer.android.com/google/play/billing/provide-refund-and-chargeback-suggestions)
- Google: [Updates to refund protection and chargeback cost responsibility](https://support.google.com/googleplay/android-developer/answer/17068375)

---

[← Previous: Responding to consumption requests](03-consumption-requests.md) · [All guides](README.md) · [Next: Receiving store notifications safely →](05-receiving-notifications.md)
