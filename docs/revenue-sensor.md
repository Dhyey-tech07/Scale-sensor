<img src="../assets/brand/revenue.svg" width="40" alt="">

# Revenue Sensor docs

The short version. The [full Revenue Sensor docs](https://revenuesensor.com/docs?utm_source=github&utm_medium=readme) cover every screen and every network in detail.

## What it does

Revenue Sensor is a marketing P&L for app businesses. It pulls daily ad spend and store or ad revenue, lines them up by date, app and country, and shows profit and margin. Revenue is net of refunds, and after tax and store fees wherever the source reports them.

No SDK, no code change and no CSV exports. It does not attribute installs and is not a replacement for an attribution tool.

## Before you start

- A Scale Sensor account (the same login works for every Sensor)
- Access to App Store Connect or the Google Play Console for at least one app
- Admin or read access to at least one ad account

## Quick start

1. Sign in and open **Integrations**.
2. Connect one ad spend source. Google Ads, Meta and TikTok use a sign-in popup. Apple Search Ads and Unity Ads take credentials you paste in.
3. Connect one revenue source.
4. Wait for the first sync. The last 10 days load within minutes, and the rest of your history fills in behind it.
5. Open the dashboard, set the range to last month and compare it with your bank payout.

## Connections

| Source | Type | What you provide |
|---|---|---|
| App Store Connect | Revenue | App Store Connect API key (Issuer ID, Key ID, .p8 file) with the Sales, Finance or Admin role, plus your Vendor Number |
| Google Play | Revenue | Sign in with a Play Console user who can view app info and financial data, plus the Cloud Storage address of your financial reports. No service account needed |
| AdMob | Ad revenue | Sign in with Google (read-only), mediation included |
| AppLovin MAX | Ad revenue | Your Report Key (not the Management or SDK key) |
| Paddle | Revenue | API key with read access to Transactions, Adjustments, Products and Addresses |
| Google Ads | Ad spend | Sign in with Google |
| Meta Ads | Ad spend | Sign in with Meta |
| TikTok Ads | Ad spend | Sign in with TikTok for Business, with ads read and App Management ticked |
| Apple Search Ads | Ad spend | Revenue Sensor generates a key pair. You paste the public key into Apple Ads (Admin user) and copy back the client, team and key IDs |
| Unity Ads | Ad spend | A service account with the Advertise Stats API Viewer role at organization level |

Step-by-step screens for each source are in the [full docs](https://revenuesensor.com/docs?utm_source=github&utm_medium=readme).

## What it reads and what it never changes

- **Reads:** daily totals of spend, revenue, installs, impressions and clicks.
- **Never changes:** a bid, a budget, a campaign, a store listing or a payout.
- **Never reads:** end-user IDs, advertising IDs, device events or your app's database.
- Conversion values reported by ad platforms are never counted as revenue. Revenue comes only from the store, ad network or payment source.

Google Ads offers no read-only sign-in scope, so the sign-in asks for full Ads access. Revenue Sensor only reads reports with it.

## How revenue is worked out

- **Revenue basis per account:** Customer paid (sale plus tax), After tax (before the store fee) or Payout (after tax and fee). Payout is the default. Google Play and Paddle offer all three.
- **App Store:** units times Developer Proceeds, which Apple reports after commission and tax, so Payout is the only basis.
- **Google Play:** charges and refunds from the monthly earnings report. The current month uses Google's provisional report until the final one arrives.
- **AdMob and AppLovin MAX:** estimated publisher earnings after the network's share.
- **Refunds** are subtracted on the day the source processed them.
- **Currency:** every amount is converted at that day's exchange rate, then shown in the currency you choose.

## How fresh the data is

- Connections are checked every 30 minutes and synced as often as your plan allows. Recent days are re-read on each sync, so late corrections are picked up.
- App Store data never includes today. Final Google Play figures arrive 4 to 5 weeks after the month ends. AppLovin keeps only the last 45 days, so connect it early.

## Plans and limits

| | Free | Starter | Pro |
|---|---|---|---|
| Integrations | 2 | 5 | Unlimited |
| History | 30 days | 90 days | 6 months |
| Refresh | Daily | Every 3 hours | Every 30 minutes |
| Manual syncs | 1 a day | 10 a day | Unlimited |
| Extras | | Team access | Team access, forecasting, Chat with Data |

Apps and ad accounts are unlimited on every plan. Prices are on the [pricing page](https://revenuesensor.com/pricing?utm_source=github&utm_medium=readme).

## Limits to know

- No per-install attribution, no SKAdNetwork and no per-user metrics such as lifetime value.
- Spend that cannot be tied to an app shows as Unattributed until you map it to an app.
- Disconnecting a source deletes the data imported through it. This cannot be undone.

## Security and privacy

- Credentials are encrypted at rest and never shown again after you save them.
- Sign-in sources never see your password. Key-based sources use keys you create and can revoke at any time.
- Card payments go through Paddle, the merchant of record.

---

[Full docs](https://revenuesensor.com/docs?utm_source=github&utm_medium=readme) · [Revenue Sensor on GitHub](../educational-repos/revenue-sensor) · [All docs](README.md) · Questions: [hello@scalesensor.com](mailto:hello@scalesensor.com)
