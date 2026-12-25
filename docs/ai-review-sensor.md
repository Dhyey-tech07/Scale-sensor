<img src="../assets/brand/aireview.svg" width="40" alt="">

# AI Review Sensor docs

The short version. The [full AI Review Sensor docs](https://aireviewsensor.com/docs?utm_source=github&utm_medium=readme) cover every screen and every network in detail.

## What it does

AI Review Sensor brings App Store, Google Play and Google Business Profile reviews into one inbox. It sorts and translates each review and drafts a reply in your brand voice and the reviewer's language. A draft waits for a person, or posts by itself only when you turn on Auto-send and it passes your rules.

## Before you start

| Platform | What you need |
|---|---|
| Apple App Store | An App Store Connect API key with Admin or App Manager access (Issuer ID, Key ID, .p8 file). An In-App Purchase key will not work |
| Google Play | A Google account with the **Reply to reviews** permission in the Play Console |
| Google Business Profile | Owner or manager access to the location |

## Quick start

1. Sign in with your Scale Sensor account. Your first sign-in creates the workspace and makes you its Owner.
2. Pick a plan. Free needs no card. Paid plans go through checkout.
3. Open **Integrations** and connect one platform. The first sync brings in up to the 100 newest reviews for each app.
4. Set your brand voice under **Reply Preferences**.
5. Send your first 10 to 15 replies by hand. When the drafts sound right, turn on Auto-send with strict rules.

## Connections

| Platform | How you connect | Can reply |
|---|---|---|
| Apple App Store | App Store Connect API key, one storefront per app connection | Yes |
| Google Play | Sign in with Google and pick your apps | Yes, if the account has Reply to reviews |
| Google Business Profile | Sign in with Google and pick your locations | Yes |

New reviews sync about every 30 minutes, and **Sync now** pulls them at once.

## How replies are approved

| Mode | What happens |
|---|---|
| Manual | No AI drafts. You write every reply |
| AI Drafts (default) | Every review gets a draft. A person approves each one before it posts |
| Auto-send | A draft posts by itself only when it passes every rule you set |

**Auto-send rules** (all must pass): minimum star rating (5 by default), which sentiments may auto-send (positive and neutral by default), a minimum AI confidence (85% by default) and a daily limit. The daily limit resets at 00:00 UTC.

**Always held for a person**, whatever your rules say: suspected spam, abusive reviews, reviews flagged for a human, reviews about money, refunds, accounts, billing or privacy, and reviews older than the moment Auto-send was turned on.

## How replies are written

- Choose a brand voice or write your own instructions, with a separate voice per app if you like.
- Add keywords to work into replies (at most one promotional mention per reply) and words to avoid.
- Replies go out in the reviewer's language. Drafts never promise fixes, dates or prices.

## Spam and rating recovery (Starter and Pro)

- Reviews with links, contact details, scam wording, disguised text or repeated text are flagged as they arrive. They stay in the inbox with a reason and are never answered automatically.
- AI Review Sensor never reports a review from its own servers. A person reports it on the store's site, or your own AI assistant does it in your signed-in browser through the [MCP connector](https://aireviewsensor.com/mcp?utm_source=github&utm_medium=readme). The store decides what to remove.
- Rating recovery shows what your rating would be without the flagged reviews, next to the real rating, never in its place. A review counts as recovered only once it is no longer visible on the store.

## Plans and limits

| | Free | Starter | Pro |
|---|---|---|---|
| AI drafts | 1,000 to start (one time, does not reset) | 10,000 a month | Unlimited |
| Apps | Unlimited | Unlimited | Unlimited |
| Team members | | Yes | Yes |
| Spam protection and keyword suggestions | | Yes | Yes |

You get warnings at 80%, 90% and 100% of your drafts. At the limit only new drafts stop: your inbox, replies and history keep working. Prices are on the [pricing page](https://aireviewsensor.com/pricing?utm_source=github&utm_medium=readme).

## Limits to know

- It cannot delete reviews. Only the store can remove a review.
- The first sync is the newest 100 reviews per app, not your whole history.
- Scheduled spam reporting runs only while your Claude or Codex app is open.

## Security and privacy

- Official platform APIs only. It never signs in to a store as you and never receives your store passwords.
- Keys and tokens are encrypted at rest and never shown again after you save them.
- Your reviews and replies are never used to train a model and never sold. The MCP connector sees only spam-flagged reviews.

---

[Full docs](https://aireviewsensor.com/docs?utm_source=github&utm_medium=readme) · [AI Review Sensor on GitHub](../educational-repos/ai-review-sensor) · [All docs](README.md) · Questions: [hello@scalesensor.com](mailto:hello@scalesensor.com)
