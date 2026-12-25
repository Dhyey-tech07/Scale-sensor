<img src="../assets/brand/refund.svg" width="40" alt="">

# Refund Sensor docs

The short version. The [full Refund Sensor docs](https://refundsensor.com/docs/introduction?utm_source=github&utm_medium=readme) cover every screen and every network in detail.

> [!NOTE]
> Apple App Store refund defense is live. Google Play support is temporarily unavailable; apps already connected stay connected.

## What it does

When a customer asks Apple for a refund, Apple sends your app a refund request (`CONSUMPTION_REQUEST`) and gives you about 12 hours to send back delivery and usage information. Refund Sensor answers every request for you, inside that window, asking Apple to decline. It works on the server through Apple's official APIs: no SDK, no code change and no new app build.

## Before you start

- Admin or Account Holder access to App Store Connect
- About five minutes

## Quick start

1. In App Store Connect, open **Users and Access > Integrations > In-App Purchase**, create a key and download the .p8 file. Apple lets you download it only once.
2. In Refund Sensor, choose **Add app > Apple App Store** and paste the Issuer ID, Key ID and .p8 file. The key is checked with Apple before it is saved.
3. Pick your apps. Each app gets its own notification URL.
4. In App Store Connect, paste that URL into the app's **App Store Server Notifications** fields for both Production and Sandbox.
5. Already using that field for RevenueCat, Adapty or Apphud? Leave it as it is and set that platform's forwarding field to your Refund Sensor URL instead.

## Connections

| Apple service | Used for |
|---|---|
| App Store Server Notifications V2 | Receiving refund requests and outcomes. Every notification's signature is checked against Apple's certificates, and forged ones are rejected |
| App Store Server API | Sending the answer and reading transaction history |
| App Store Connect API | Checking your key and listing your apps |

## How a refund request is answered

- Only new refund requests get an answer. Final events such as a completed refund or a revoked purchase are recorded on the case but not answered.
- The answer tells Apple the purchase was delivered and that you prefer the refund to be declined. For consumable purchases it also reports the item as used.
- If a send fails, Refund Sensor tries again several times while Apple's window is open.
- Apple makes the final decision. Each case shows the request, Apple's decision and the result.

## Notification forwarding

- **Into Refund Sensor:** keep your current subscription platform on the Apple URL and let it pass notifications on.
- **Out of Refund Sensor (paid plans):** Refund Sensor sends every checked notification on to a URL of yours, unchanged, in Apple's original format. Forwarding pauses while the workspace is on Free.

## Plans and limits

| | Free | Starter | Pro |
|---|---|---|---|
| Refunds defended | $1,000 in total (one time) | $2,500 a month | Unlimited |
| Apps | Unlimited | Unlimited | Unlimited |
| Team members and forwarding | | Yes | Yes |

Only refunds that Apple actually declines count toward the limit. Once you reach it, new requests are still recorded but not answered. After an upgrade, skipped requests get an answer only if their 12-hour window is still open. Prices are on the [pricing page](https://refundsensor.com/pricing?utm_source=github&utm_medium=readme).

## Security and privacy

- Your Apple key is encrypted (AES-256) and decrypted only in memory at the moment an answer is sent. It is never written to logs.
- Refund Sensor never asks for your Apple ID password.
- Raw Apple notifications are deleted after 90 days.

---

[Full docs](https://refundsensor.com/docs/introduction?utm_source=github&utm_medium=readme) · [Refund Sensor on GitHub](../educational-repos/refund-sensor) · [All docs](README.md) · Questions: [hello@scalesensor.com](mailto:hello@scalesensor.com)
