# 02. The Apple refund request process

> [!NOTE]
> **Draft outline.** The full step-by-step tutorial is being written. This page shows exactly what it will cover.

**Time to read:** 8 min · **Level:** Beginner · **Last reviewed:** December 2026

## You will learn

- How customers request a refund from Apple
- Which App Store Server Notifications you receive and when
- What REFUND, REFUND_DECLINED and REFUND_REVERSED mean
- How to keep access in sync with the outcome

## Before you start

- App Store Server Notifications (Version 2) turned on for your app
- A server URL that can receive notifications

## Steps this guide will walk through

1. See how a customer starts a request, including your app's refund request sheet
2. Follow the optional CONSUMPTION_REQUEST step
3. Receive the outcome notification
4. Revoke access on REFUND and restore it on REFUND_REVERSED
5. Log every outcome against the original transaction

## Worked example

Three invented refund requests for the same app: one approved, one declined and one approved then reversed. The guide shows the notifications each one produces.

## Common mistakes

- Ignoring REFUND_REVERSED and leaving a paying customer without access
- Logging refunds by notification date only, without the original order
- Testing only in production

## Official sources

- Apple: [App Store Server API](https://developer.apple.com/documentation/appstoreserverapi)
- Apple: [Support customers and handle refunds (WWDC21)](https://developer.apple.com/videos/play/wwdc2021/10175/)
- Apple: [Explore App Store server APIs for In-App Purchase (WWDC24)](https://developer.apple.com/videos/play/wwdc2024/10062/)

---

[← Previous: Understanding app refunds](01-understanding-refunds.md) · [All guides](README.md) · [Next: Responding to consumption requests →](03-consumption-requests.md)
