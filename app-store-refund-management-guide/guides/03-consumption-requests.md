# 03. Responding to consumption requests

> [!NOTE]
> **Draft outline.** The full step-by-step tutorial is being written. This page shows exactly what it will cover.

**Time to read:** 10 min · **Level:** Intermediate · **Last reviewed:** December 2026

## You will learn

- What a CONSUMPTION_REQUEST notification asks for
- How the 12 hour response window works
- What each consumption field means, in plain words
- Why the consent field must reflect what really happened

## Before you start

- App Store Server API keys for your app
- Records of what each customer used: delivery status, usage, account age

## Steps this guide will walk through

1. Detect a CONSUMPTION_REQUEST notification on your server
2. Look up the purchase and what the customer actually used
3. Read Apple's current documentation on every field, including consent
4. Build the response with accurate values only
5. Send it with the Send Consumption Information endpoint inside the window
6. Record what you sent and the final outcome

## Worked example

An invented customer buys a yearly subscription, uses it for two days and asks for a refund. The guide shows how to describe that usage accurately, field by field.

## Common mistakes

- Sending a response that does not match what really happened
- Missing the 12 hour window because notifications queue up
- Treating the response as a way to block refunds instead of informing a fair decision

## Official sources

- Apple: [Send Consumption Information](https://developer.apple.com/documentation/appstoreserverapi/send-consumption-information-v1)
- Apple: [App Store Server API](https://developer.apple.com/documentation/appstoreserverapi)
- Apple: [Explore App Store server APIs for In-App Purchase (WWDC24)](https://developer.apple.com/videos/play/wwdc2024/10062/)

---

[← Previous: The Apple refund request process](02-apple-refund-process.md) · [All guides](README.md) · [Next: Google Play refunds and chargebacks →](04-google-play-refunds-and-chargebacks.md)
