# 01. Collecting your reviews

> [!NOTE]
> **Draft outline.** The full step-by-step tutorial is being written. This page shows exactly what it will cover.

**Time to read:** 6 min · **Level:** Beginner · **Last reviewed:** December 2026

## You will learn

- Where to read reviews in App Store Connect and Play Console
- How to get reviews through each store's API
- Which fields to keep: date, stars, text, version, country
- How to keep one file for both stores

## Before you start

- An App Store Connect or Play Console role that can see reviews
- API access, if you want to automate collection

## Steps this guide will walk through

1. Open the ratings and reviews page on each store
2. Decide how often you will collect: daily or weekly
3. Pull reviews through the App Store Connect API and the Google Play Developer API
4. Save them into one CSV with the same columns for both stores
5. Add the app version to every row where the store provides it

## Worked example

Invented reviews from both stores for one week are merged into the tagging template, ready for the next guide.

## Common mistakes

- Keeping reviews in two places with different columns
- Dropping the app version, which you need to find bugs
- Only reading reviews on the store page, where you see a small slice

## Official sources

- Apple: [Customer Reviews in the App Store Connect API](https://developer.apple.com/documentation/appstoreconnectapi/customer-reviews)
- Google: [Reply to Reviews](https://developers.google.com/android-publisher/reply-to-reviews)

---

[All guides](README.md) · [Next: How to analyze negative reviews →](02-negative-reviews.md)
