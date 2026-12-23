# How to collect your App Store and Google Play reviews in one place

**By the end you will have one CSV file that holds every App Store and Google Play review with the same six columns, ready to sort, count and share.**

**Time:** 20 min · **Level:** Beginner · **You need:** access to App Store Connect and Play Console, a spreadsheet · **Last reviewed:** December 2026

## What you will build

- A list of every place your reviews live, per store and per platform
- A repeatable way to pull reviews from each store, by hand or through the official APIs
- One reviews file with the columns `date, store, rating, version, country, text`
- A simple routine that keeps the file complete without duplicates

```mermaid
flowchart LR
    A["App Store<br/>Connect"] --> C["Map to<br/>6 columns"]
    B["Google Play<br/>Console"] --> C
    C --> D["Remove<br/>duplicates"]
    D --> E["reviews.csv"]
```

## Step 1: List every place your reviews live

Before you export anything, write down where reviews come from. Most teams miss one source and then wonder why the numbers do not match what they see in the store.

| Source | Where to read it | Notes |
|---|---|---|
| App Store | App Store Connect, select the app, then **Ratings and Reviews** in the sidebar | Choose the platform at the top right if your app runs on more than one |
| Google Play | Play Console, **Ratings and reviews**, then **Reviews** | You can filter by date, language, reply state, star rating, app version and device |

**Done when:** you have one row per app and platform in a small "sources" list at the top of your sheet.

## Step 2: Agree on the six columns first

Each store gives you different fields with different names. Decide the target shape now, so every export lands in the same place.

| Column | What goes in it | Example |
|---|---|---|
| `date` | The day the review was written or last edited, as `YYYY-MM-DD` in UTC | `2026-12-08` |
| `store` | `App Store` or `Google Play` | `Google Play` |
| `rating` | Stars, 1 to 5 | `2` |
| `version` | App version the review is about, if the store provides it | `4.2.0` |
| `country` | Store territory code, if the store provides it (Apple uses three-letter codes) | `USA` |
| `text` | Title and body joined with `. ` | `Crashes on export. Happens every time.` |

You can add two optional columns that help later: `review_id` (to remove duplicates) and `language`. The [review tagging template](../templates/review-tagging-template.csv) starts with the same six columns and adds columns for tags (category, sentiment, owner, status, notes). Add `review_id` and `language` at the end if you use them.

> [!IMPORTANT]
> Use one time zone for every date. Google Play review reports use UTC, so converting Apple dates to UTC too keeps your weekly counts honest. A review written late on a Sunday in California can be Monday in UTC.

**Done when:** your sheet has a header row with these columns and nothing else is mixed in.

## Step 3: Pull your Google Play reviews

You have two official options. Use the report for history and the API for fresh reviews.

**Option A: the Reviews report (good for history).** In Play Console, open the Play apps reports page and select **Reviews**. Google delivers reviews as monthly CSV files, one per month. Data is captured daily and posted within 3 to 7 days. The same files are also in your Cloud Storage bucket under `reviews/`.

The report columns you need:

| Report column | Goes to |
|---|---|
| Review Submit Date and Time | `date` (already UTC) |
| Star Rating | `rating` |
| App Version Name | `version` |
| Review Title + Review Text | `text` |
| Reviewer Language | `language` (optional) |

> [!NOTE]
> Google's review data includes the reviewer's language, not their country. Leave `country` blank for Google rows and keep the language column instead. Do not guess a country from a language.

If your spreadsheet shows strange characters when you open the file, the file is probably UTF-16 encoded. Import it with UTF-16 encoding instead of double-clicking it.

**Option B: the Google Play Developer API (good for fresh reviews).** The Reply to Reviews API lists reviews through `reviews.list`. Know its limits before you build on it:

- It returns only reviews for **production** versions of your app.
- It returns only reviews **with text**. Star-only ratings are not included.
- It returns only reviews created or modified **within the last week**.
- `appVersionName`, `device` and `reviewerLanguage` appear in some results, not all.
- Pages hold 10 reviews by default and up to 100 with `maxResults`. The quota is 200 GET requests per hour per app.

In the API, the title and body come in one `text` field separated by a tab. Replace the tab with `. ` when you fill your `text` column.

**Done when:** you have last month's report plus this week's API pull in a raw tab.

## Step 4: Pull your App Store reviews

**Option A: by hand.** In App Store Connect, open **Ratings and Reviews** and copy new reviews into your raw tab. This is fine for a few dozen reviews a week.

**Option B: the App Store Connect API.** Use an App Store Connect API key and call:

```text
GET https://api.appstoreconnect.apple.com/v1/apps/{id}/customerReviews?sort=-createdDate&limit=200
```

`sort=-createdDate` gives you the newest reviews first, and `limit` goes up to 200. You can also filter with `filter[territory]` and `filter[rating]`. Each review has these attributes:

| API attribute | Goes to |
|---|---|
| `createdDate` | `date` (convert to UTC) |
| `rating` | `rating` |
| `territory` | `country` |
| `title` + `body` | `text` |
| `reviewerNickname` | Do not copy. You do not need it for analysis |

> [!WARNING]
> The App Store review data has no app version field. To fill `version` for Apple rows, match each review's date to your release dates (the version live in the store that day). Users update over several days, so treat it as "most likely version" and mark it, for example `5.1.0?`.

**Done when:** your raw tab holds the newest App Store reviews back to the date of your last pull.

## Step 5: Map everything into the six columns

Now copy the raw rows into your main sheet in the agreed shape. Keep the raw tab untouched, so you can always redo the mapping.

```csv
date,store,rating,version,country,text,review_id
2026-12-08,App Store,1,5.1.0?,USA,Crashes on export. Every single time.,2000000000000001
2026-12-08,Google Play,2,5.1.0,,Export broken. App closes when I tap Export.,gp-0000-0001
2026-12-09,App Store,5,5.1.0?,GBR,Lovely app. Use it every day.,2000000000000002
```

**Done when:** every row has a date, store, rating and text. Version and country may be blank where the store does not provide them.

## Step 6: Remove duplicates and set a schedule

Duplicates creep in for two reasons: overlapping pulls, and edited reviews. When a user edits a Google Play review, it shows up again as "modified". Keep one row per `review_id` and keep the latest version of the text and rating.

Because the Google API only covers the last week, pull **at least once a week**. Daily is safer. Then once a month, compare your Google rows with the monthly Reviews report to catch anything you missed.

**Done when:** a filter on `review_id` shows no repeats, and you have a calendar reminder for the next pull.

## Worked example

Example Studio publishes Example App on both stores. Here is one week of collection, all numbers invented.

| Source | Rows pulled | Duplicates removed | Unique reviews |
|---|---|---|---|
| App Store API (one pull) | 48 | 0 | 48 |
| Google Play API (two pulls, Monday and Thursday) | 103 | 8 | 95 |
| **Total** | **151** | **8** | **143** |

The math: 48 + 103 = 151 rows pulled. The two Google pulls overlapped, and 8 reviews appeared in both (5 repeats, 3 edited reviews where the newer text was kept). 151 - 8 = 143 unique reviews.

Example Studio released version 5.1.0 on December 3. Apple reviews from December 4 onward were marked `5.1.0?`. Google rows carried `5.1.0` from `appVersionName` where it was present.

## Try it yourself

Map these three invented raw records to the six columns (plus `review_id`):

1. Apple: `createdDate` 2026-12-10T09:30:00Z, `rating` 4, `territory` CAN, `title` "Nice update", `body` "Faster than before.", id 2000000000000003. Version 5.1.0 was live that day.
2. Google API: `lastModified` 2026-12-10 (UTC), `starRating` 1, `text` "Login fails[TAB]Code never arrives", `appVersionName` 5.1.0, `reviewerLanguage` en, id gp-0000-0002.
3. Google API: the same review gp-0000-0002 pulled again on 2026-12-11, now with `starRating` 3 and text "Login fails[TAB]Fixed after reinstall".

<details>
<summary><strong>Show the answer</strong></summary>

```csv
date,store,rating,version,country,text,review_id
2026-12-10,App Store,4,5.1.0?,CAN,Nice update. Faster than before.,2000000000000003
2026-12-11,Google Play,3,5.1.0,,Login fails. Fixed after reinstall.,gp-0000-0002
```

Record 3 is an edit of record 2, so you keep only the latest one. Country stays blank for the Google row because Google gives a language (`en`), not a country. The Apple version carries a `?` because it is inferred from the release date.

</details>

## Common mistakes

- **Mixing time zones.** Apple and Google dates end up a day apart. Fix: convert every date to UTC before you count anything.
- **Treating the Google API as complete history.** It only covers the last week. Fix: use the monthly Reviews report for anything older.
- **Guessing a country from a language.** Spanish speakers live in many countries. Fix: leave `country` blank for Google rows.
- **Keeping both copies of an edited review.** That counts one person twice. Fix: one row per `review_id`, latest version only.
- **Copying reviewer names into shared sheets.** You do not need them. Fix: drop names at the raw step.

## Checklist

- [ ] I listed every app, platform and store where reviews arrive
- [ ] My sheet uses the columns `date, store, rating, version, country, text`
- [ ] All dates are converted to UTC
- [ ] Apple versions are inferred from release dates and marked with `?`
- [ ] Duplicates are removed by `review_id`, keeping the latest edit
- [ ] I pull Google reviews at least weekly and check the monthly report

## Official sources

- Apple: [Customer Reviews in the App Store Connect API](https://developer.apple.com/documentation/appstoreconnectapi/customer-reviews)
- Apple: [List all customer reviews for an app](https://developer.apple.com/documentation/appstoreconnectapi/get-v1-apps-_id_-customerreviews)
- Apple: [Respond to reviews](https://developer.apple.com/help/app-store-connect/monitor-ratings-and-reviews/respond-to-reviews/)
- Google: [Reply to Reviews](https://developers.google.com/android-publisher/reply-to-reviews)
- Google: [Download and export monthly reports](https://support.google.com/googleplay/android-developer/answer/6135870)
- Google: [View and analyze your app's ratings and reviews](https://support.google.com/googleplay/android-developer/answer/138230)

---

[All tutorials](README.md) · [Next: How to analyze App Store customer reviews →](02-analyze-app-store-customer-reviews.md)

<sub>Want this done automatically? AI Review Sensor brings your App Store, Google Play and Google Business Profile reviews into one inbox, sorts them by sentiment, topic and intent, and drafts replies in your brand voice that nothing posts until you approve. [Start free](https://aireviewsensor.com/?utm_source=github&utm_medium=docs&utm_campaign=ai-review-sensor-tutorials), no credit card required.</sub>
