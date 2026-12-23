# 05. Receiving store notifications safely

> [!NOTE]
> **Draft outline.** The full step-by-step tutorial is being written. This page shows exactly what it will cover.

**Time to read:** 10 min · **Level:** Intermediate · **Last reviewed:** December 2026

## You will learn

- Why you must verify every notification before trusting it
- How to store first and process second
- How to ignore duplicates with the notification's unique ID
- How to keep sandbox and production apart

## Before you start

- A server endpoint for each store
- Apple's official App Store Server Library for your language

## Steps this guide will walk through

1. Receive the request and save the raw body
2. Verify Apple's signed payload with the official library
3. Check the environment field and route sandbox events away from real data
4. Skip any notification ID you have already processed
5. Reply quickly, then process the event in the background
6. Alert yourself when notifications stop arriving

## Worked example

An invented burst of five notifications, two of them retries of the same event, shows how the duplicate check keeps your refund count correct.

## Common mistakes

- Trusting a notification without verifying its signature
- Doing slow work before replying, which causes retries
- Counting sandbox refunds in your real refund rate

## Official sources

- Apple: [App Store Server API](https://developer.apple.com/documentation/appstoreserverapi)
- Apple: [Explore App Store server APIs for In-App Purchase (WWDC24)](https://developer.apple.com/videos/play/wwdc2024/10062/)
- Google: [Fight fraud and abuse](https://developer.android.com/google/play/billing/security)

---

[← Previous: Google Play refunds and chargebacks](04-google-play-refunds-and-chargebacks.md) · [All guides](README.md) · [Next: Measuring your refund rate →](06-refund-rate.md)
