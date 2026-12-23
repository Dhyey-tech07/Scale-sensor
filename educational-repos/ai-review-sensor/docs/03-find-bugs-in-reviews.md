# How to find bugs in your reviews before they hurt your rating

**By the end you will have a per-version view of bug reviews, a simple rule for spotting a broken release, and one evidence-backed bug ticket your engineers can act on.**

**Time:** 25 min · **Level:** Intermediate · **You need:** your tagged reviews from [tutorial 02](02-analyze-app-store-customer-reviews.md), your release dates · **Last reviewed:** December 2026

## What you will build

- A table of bug reviews per app version, as a count and as a share
- A quick way to tell a new bug from an old one after a release
- A habit of catching bug reports hidden in 4 and 5 star reviews
- One bug ticket with counts, quotes, versions and devices

```mermaid
flowchart LR
    A["Tagged<br/>reviews"] --> B["Group by<br/>version"]
    B --> C{"Bug share<br/>jumped?"}
    C -- Yes --> D["Group by<br/>symptom"]
    D --> E["Write one<br/>bug ticket"]
    C -- No --> F["Check again<br/>next week"]
```

## Step 1: Fill the version on every bug review

A bug review without a version is hard to act on. You cannot tell whether the last release caused it or whether it has been there for a year.

| Store | Where the version comes from |
|---|---|
| Google Play | `App Version Name` in the monthly Reviews report, or `appVersionName` in the API (present in some results, not all) |
| App Store | No version field in the review data. Use the version that was live in the store on the review date, and mark it with `?` |

Some reviewers also name the version in the text ("since version 4.2"). When they do, trust the text over your date guess.

**Done when:** every row tagged Crash or bug has a value in `version`, even if it is marked as inferred.

## Step 2: Count bug reviews per version, as a share

Raw counts mislead. A popular release gets more reviews of every kind. Divide by the total number of reviews for that version.

```text
bug share = Crash or bug reviews for the version / all reviews for the version
```

Put the versions in release order in one table, with the release date next to each.

> [!TIP]
> Include Performance alongside Crash or bug if your app is sensitive to speed. A release that makes the app slow usually shows up as "laggy" and "battery" reviews before anyone says "crash".

**Done when:** you have one row per version with total reviews, bug reviews and bug share.

## Step 3: Spot the jump after a release

Compare each new version with the one or two before it. A bug share that is clearly higher than the previous versions, with enough reviews behind it to not be noise, points to a regression.

A practical starting rule (your own, not a store rule): flag a release when its bug share is **at least double** the previous version **and** it has **at least 10** bug reviews. Adjust both numbers to your volume once you have a few months of history.

Two things make the jump look smaller than it is:

- **Users update gradually.** Reviews for the old version keep arriving for days after a release. Count by version, not by week, where you can.
- **Apple versions are inferred.** A crash on the new version can be filed under the old one if the reviewer had not updated yet. Read the text for clues like "after the update".

**Done when:** you can say, with numbers, whether the latest release is better, the same or worse than the one before.

## Step 4: Look for bugs in high-star reviews

Many happy users still report problems. "Great app but it crashes when I export" is 5 stars and a clear bug report. If you filter for 1 and 2 star reviews only, you miss these.

Filter for **rating 4 or 5** and **category Crash or bug**. Read every one. These reviewers like the product, so they often describe the problem more calmly and in more detail.

> [!IMPORTANT]
> Keyword tags are a starting point. Read the bug reviews themselves before you write a ticket. "It crashed my hopes, no dark mode" is a feature request, not a crash.

**Done when:** high-star bug reports are counted in the same theme as the low-star ones.

## Step 5: Group bug reviews by symptom

"Crash or bug" is a category, not a bug. Inside the flagged version, read the bug reviews and group them by what the user saw: "crash on export", "freezes on login screen", "photos missing after update". Use the user's words for the group name.

For each group, note the count, the star average and, for Google rows, the `device` and `androidOsVersion` fields when present.

**Done when:** the largest symptom group is clear and has a count.

## Step 6: Write one evidence-backed bug ticket

One good ticket beats ten vague ones. Use this structure:

```text
Title:        Crash on PDF export in 5.1.0 (iOS and Android)
First seen:   2026-12-04, the day after 5.1.0 release
Versions:     5.1.0 (Google, from report); 5.1.0? (Apple, inferred)
Evidence:     31 reviews in 7 days, 6 of them 4 or 5 stars
Impact:       bug share 32.5% in 5.1.0 vs 8.1% in 5.0.0
Devices:      from Google rows, e.g. phones and tablets, several OS versions
Quotes:       "Crashes when I tap Export" (1 star)
              "Great app but export closes it" (5 stars)
Steps (guess): open a document, tap Export, choose PDF
Owner:        mobile team
```

Keep quotes short and never include the reviewer's name. Link the ticket to the rows in your sheet, so anyone can check the count.

**Done when:** an engineer can read the ticket and start reproducing without asking you a question.

## Step 7: Close the loop after the fix

When the fix ships, watch the next version's bug share and the symptom group count. Then reply to the reviewers who reported it, as covered in [tutorial 04](04-reply-to-app-reviews.md). Users can update their review after you reply.

**Done when:** the symptom count drops in the fixed version and the reviewers have a reply.

## Worked example

Example Studio released Example App 5.0.0 on November 5 and 5.1.0 on December 3. All numbers are invented.

| Version | Released | All reviews | Bug reviews | Bug share |
|---|---|---|---|---|
| 4.9.0 | Oct 15 | 180 | 14 | 14 / 180 = 7.8% |
| 5.0.0 | Nov 5 | 210 | 17 | 17 / 210 = 8.1% |
| 5.1.0 | Dec 3 | 160 | 52 | 52 / 160 = 32.5% |

5.1.0 passes both parts of the starting rule: 32.5% is about four times 8.1% (32.5 / 8.1 = 4.0), and 52 bug reviews is more than 10.

Inside 5.1.0, the 52 bug reviews group like this:

| Symptom | Reviews | Share of bug reviews | 4 or 5 star |
|---|---|---|---|
| Crash on PDF export | 31 | 31 / 52 = 59.6% | 6 |
| Freezes on login screen | 9 | 9 / 52 = 17.3% | 0 |
| Other, single reports | 12 | 12 / 52 = 23.1% | 1 |

Check: 31 + 9 + 12 = 52. The export crash is the ticket to write first. Six of its 31 reports came from 4 and 5 star reviews, so a "1 and 2 star only" filter would have shown 25 instead of 31.

## Try it yourself

An invented app has these numbers. Which release, if any, should you flag using the starting rule (double the previous share and at least 10 bug reviews)?

| Version | All reviews | Bug reviews |
|---|---|---|
| 2.0 | 120 | 9 |
| 2.1 | 140 | 11 |
| 2.2 | 90 | 25 |

<details>
<summary><strong>Show the answer</strong></summary>

- 2.0: 9 / 120 = 7.5%
- 2.1: 11 / 140 = 7.9%. Not double 7.5%, and only 11 bug reviews, so no flag.
- 2.2: 25 / 90 = 27.8%. That is 27.8 / 7.9 = 3.5 times the previous share, with 25 bug reviews. **Flag 2.2.**

Note that 2.2 has fewer reviews in total than 2.1, but its bug share is much higher. Counting raw bug reviews alone (25 vs 11) shows the problem, but the share shows how big it is.

</details>

## Common mistakes

- **Comparing raw counts between versions.** A busy release looks worse than it is. Fix: compare bug share.
- **Ignoring 4 and 5 star reviews.** You miss calm, detailed bug reports. Fix: filter Crash or bug at every rating.
- **Trusting inferred Apple versions blindly.** Some reviews belong to the previous version. Fix: mark them with `?` and read the text.
- **One ticket per review.** Engineers drown in duplicates. Fix: group by symptom and write one ticket with a count.
- **Pasting reviewer names into tickets.** They are not needed and travel further than you think. Fix: quote text only.

## Checklist

- [ ] Every bug review has a version, inferred ones marked with `?`
- [ ] I track bug share per version, not raw counts
- [ ] I have a written rule for when a release gets flagged
- [ ] I read 4 and 5 star bug reviews every week
- [ ] My bug ticket has a count, a share, quotes and versions
- [ ] I check the bug share again after the fix ships

## Official sources

- Apple: [Ratings, reviews, and responses](https://developer.apple.com/app-store/ratings-and-reviews/)
- Apple: [Customer Reviews in the App Store Connect API](https://developer.apple.com/documentation/appstoreconnectapi/customer-reviews)
- Google: [Reply to Reviews](https://developers.google.com/android-publisher/reply-to-reviews)
- Google: [Download and export monthly reports](https://support.google.com/googleplay/android-developer/answer/6135870)
- Google: [View and analyze your app's ratings and reviews](https://support.google.com/googleplay/android-developer/answer/138230)

---

[← Previous: How to analyze App Store customer reviews](02-analyze-app-store-customer-reviews.md) · [All tutorials](README.md) · [Next: How to reply to app reviews (with examples) →](04-reply-to-app-reviews.md)

<sub>Want this done automatically? AI Review Sensor brings your App Store, Google Play and Google Business Profile reviews into one inbox, sorts them by sentiment, topic and intent, and drafts replies in your brand voice that nothing posts until you approve. [Start free](https://aireviewsensor.com/?utm_source=github&utm_medium=docs&utm_campaign=ai-review-sensor-tutorials), no credit card required.</sub>
