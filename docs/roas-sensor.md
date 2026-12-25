<img src="../assets/brand/roas.svg" width="40" alt="">

# ROAS Sensor docs

The short version. The [full ROAS Sensor docs](https://roassensor.com/docs/introduction?utm_source=github&utm_medium=readme) cover every screen and every network in detail.

## What it does

ROAS Sensor follows the path from ad click to install or visit to sale, decides which ad earned the sale, and divides that revenue by what the ad cost. Revenue comes only from a signed store notification or your own server, never from the app or browser. When the evidence runs out, a sale is shown as unattributed instead of guessed.

ROAS Sensor is free on every Scale Sensor account, with every feature included.

## Before you start

- A build of your app you can ship (for a website: access to the page `<head>` or a tag manager)
- A revenue source: App Store or Google Play server notifications, RevenueCat, Stripe or your own server
- Access to your ad accounts
- A Scale Sensor account (sign in with your email and a 6-digit code)

## Quick start (apps)

1. Create the app in ROAS Sensor with its Android package name or iOS bundle ID. Android and iOS versions are two separate apps.
2. Add the SDK and start it. The first install shows on the **Testing** tab.
3. Put the visitor ID on each purchase: `obfuscatedAccountId` on Android, `appAccountToken` on iOS. Without it, sales are booked as unattributed.
4. Connect store revenue: App Store, Google Play or RevenueCat.
5. Test on a real device, then connect your ad accounts.

## SDKs

| Platform | Guide |
|---|---|
| iOS (iOS 14 and later) | [iOS SDK](https://roassensor.com/docs/ios-sdk?utm_source=github&utm_medium=readme) |
| Android | [Android SDK](https://roassensor.com/docs/android-sdk?utm_source=github&utm_medium=readme) |
| Flutter | [Flutter SDK](https://roassensor.com/docs/flutter-sdk?utm_source=github&utm_medium=readme) |
| React Native | [React Native SDK](https://roassensor.com/docs/react-native-sdk?utm_source=github&utm_medium=readme) |
| Unity | [Unity SDK](https://roassensor.com/docs/unity-sdk?utm_source=github&utm_medium=readme) |
| Websites | One script tag: [introduction](https://roassensor.com/docs/introduction?utm_source=github&utm_medium=readme) |

Copy the exact install line from the SDK tab in your ROAS Sensor panel: version numbers change, and the panel always shows the current one.

## Ad platform connections

| Platform | How you connect |
|---|---|
| Meta | Sign in with Meta (ads read), or paste a system user token |
| Google Ads | Sign in with Google, or paste a refresh token |
| TikTok | Sign in with TikTok for Business, or paste a long-term token |
| Apple Ads | A key pair. A Read Only role is enough for reporting |
| Mintegral | Access key and API key |
| AppLovin | Report Key |
| Unity Ads | Service account with the Advertise Stats API Viewer role |
| ChatGPT Ads | Advertiser API key |

Spend is only read. Two things can write, and both are off until you turn them on: sending conversions back to Meta, Google Ads, TikTok and ad network postbacks, and Apple Ads keyword rules, which start in Preview and need a manager role to change bids or budgets.

## How attribution works

- **Who bought:** matched by ad click ID first, then by identity (visitor ID, or email or phone hashed on the device), then by visitor ID alone.
- **Probabilistic matching** (IP and device signals) is off by default, has a 3-hour window when on, and its revenue is reported separately.
- **Models:** last touch (default), first touch, linear and time decay.
- **Windows:** 7 days for clicks and 24 hours for views by default. Each network can have its own, from 1 to 90 days for clicks and 1 to 168 hours for views.
- **Refunds** carry the original sale's attribution with a negative amount, so they come off the same campaign.

## Privacy

- **iOS:** you choose when to show the App Tracking Transparency prompt. No advertising ID is read without consent. The SDK ships its own privacy manifest.
- **Collected:** the install (store referrer or Apple Ads attribution, device model, OS, app and SDK versions), opens and sessions, funnel events, identity hashed on the device, and the advertising ID when the user allows it.
- **Never collected:** names, raw contact details, precise location or purchase amounts from the app.
- **Consent:** `setConsent(false)` for "do not sell or share" requests, and Google consent flags for the EU, EEA and UK. IP addresses are not stored, and advertising IDs are stored hashed.

## Limits to know

- It does not manage bids or budgets, except Apple Ads rules you turn on.
- Apple Ads gets no conversions back, because Apple has no conversions API.
- On iOS, a first install is matched for certain only through Apple Ads. Other iOS installs need probabilistic matching or the opt-in clipboard match.
- Some networks accept tracking links only from attribution providers they have approved.
- Revenue sent with in-app events is never counted.

---

[Full docs](https://roassensor.com/docs/introduction?utm_source=github&utm_medium=readme) · [ROAS Sensor on GitHub](../educational-repos/roas-sensor) · [All docs](README.md) · Questions: [hello@scalesensor.com](mailto:hello@scalesensor.com)
