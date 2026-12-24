<div align="center">

<img src="../../assets/brand/refund.svg" width="64" alt="">

# Refund Sensor

**Answer every Apple refund request before the deadline**

[![App Store: live](https://img.shields.io/badge/App_Store-live-22C55F?style=flat-square)](https://refundsensor.com?utm_source=github&utm_medium=readme)
[![Google Play: paused](https://img.shields.io/badge/Google_Play-paused-8b949e?style=flat-square)](https://refundsensor.com?utm_source=github&utm_medium=readme)
[![plan: free forever](https://img.shields.io/badge/plan-free_forever-22C55F?style=flat-square)](https://refundsensor.com/pricing?utm_source=github&utm_medium=readme)
[![setup: no SDK](https://img.shields.io/badge/setup-no_SDK-22C55F?style=flat-square)](https://refundsensor.com/docs/introduction?utm_source=github&utm_medium=readme)

[Website](https://refundsensor.com?utm_source=github&utm_medium=readme) ·
[Docs](https://refundsensor.com/docs/introduction?utm_source=github&utm_medium=readme) ·
[Pricing](https://refundsensor.com/pricing?utm_source=github&utm_medium=readme) ·
[Changelog](https://refundsensor.com/changelog?utm_source=github&utm_medium=readme) ·
[Blog](https://refundsensor.com/blog?utm_source=github&utm_medium=readme) ·
[Free guides](#free-guides)

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/overview-dark.svg">
  <img src="assets/overview-light.svg" alt="Diagram: Apple refund notifications flow into Refund Sensor, which answers them and reports what was saved." width="100%">
</picture>

</div>

<br>

Stop losing revenue to unfair refunds. **Refund Sensor** is automatic refund protection for iOS apps: it answers every Apple refund request (`CONSUMPTION_REQUEST`) with real transaction evidence, before Apple's deadline.

New to Refund Sensor? [Start free](https://refundsensor.com?utm_source=github&utm_medium=readme) with no credit card. Setup takes about five minutes and needs no SDK, no code change and no new app build.

> [!NOTE]
> Apple App Store refund defense is live. Google Play support is temporarily unavailable.

## What it does

| Feature | What you get |
|---|---|
| **Answered inside Apple's deadline** | Every refund request gets a reply with delivery and usage evidence, with retries if a send fails |
| **One case per refund** | Each refund request, Apple's decision and the result in one place |
| **What you kept** | Money saved, success rate, refund requests and money at risk |
| **Why customers refund** | Refund reasons by app, product and country |
| **Every app, one dashboard** | Unlimited apps on every plan |
| **Works with your tools** | Keep RevenueCat, Adapty or Apphud: they can forward Apple's notifications, and paid plans can forward them on again |
| **Team roles** | Manager, Developer and Sales & Marketing access |

## Connects to

| Apple service | Used for |
|---|---|
| App Store Server Notifications V2 | Receiving refund requests and refund outcomes. Apple signs each one, and forged requests are rejected |
| App Store Server API | Sending the reply and reading transaction history |
| App Store Connect API | Checking your key and listing your apps |

You paste an In-App Purchase key into Refund Sensor and the notification URL into App Store Connect. Refund Sensor never asks for your Apple ID password. Keys are encrypted and never written to logs.

## Free guides

**App Store Refund Management**: 5 step-by-step tutorials with worked examples, an exercise, a checklist and official sources. You don't need Refund Sensor to use them.

| | Tutorial | Time |
|:-:|---|---|
| 1 | [How app refunds work on the App Store and Google Play](docs/01-how-app-refunds-work.md) | 12 min |
| 2 | [How to monitor mobile app refunds](docs/02-monitor-mobile-app-refunds.md) | 20 min |
| 3 | [How to respond to Apple consumption requests correctly](docs/03-respond-to-apple-consumption-requests.md) | 20 min |
| 4 | [Google Play refunds, voided purchases and chargeback reviews](docs/04-google-play-refunds-and-chargebacks.md) | 20 min |
| 5 | [How to measure and reduce your refund rate](docs/05-measure-and-reduce-refund-rate.md) | 15 min |

New here? Start with [How app refunds work on the App Store and Google Play](docs/01-how-app-refunds-work.md).

### Templates

| Template | Use it to |
|---|---|
| [`refund-log-template.csv`](templates/refund-log-template.csv) | Log every refund with its store, product and reason |
| [`refund-reason-tracker.csv`](templates/refund-reason-tracker.csv) | Count refunds by reason and spot patterns |
| [`weekly-refund-review.md`](templates/weekly-refund-review.md) | Run a 15-minute weekly refund review |

### Free tool

**[Refund Tracking Spreadsheet](../../free-tools/refund-tracker)**: Log App Store refunds and Google Play refunds and chargebacks, and get your monthly refund rate, reasons and outcomes calculated. Works in Excel and Google Sheets. [Open it in your browser](https://dhyey-tech07.github.io/Scale-sensor/free-tools/refund-tracker/).

## Part of Scale Sensor

Refund Sensor is one of the Sensors in [Scale Sensor](https://scalesensor.com?utm_source=github&utm_medium=readme): one account, one bill and one console for your app business. Also see [Revenue Sensor](../revenue-sensor) · [AI Review Sensor](../ai-review-sensor) · [ROAS Sensor](../roas-sensor) · [ASO Sensor](../aso-sensor).

## Get help

- Refund Sensor questions: the [help center](https://refundsensor.com/help?utm_source=github&utm_medium=readme) or [hello@scalesensor.com](mailto:hello@scalesensor.com)
- Found a mistake in a guide? Open an issue with a link to the official source

---

<sub>App Store and Apple are trademarks of Apple Inc. Google Play is a trademark of Google LLC. Other product names belong to their owners. The guides here are independent and not endorsed by Apple or Google.</sub> Example data in the guides is invented. Nothing here is financial, tax or legal advice.
