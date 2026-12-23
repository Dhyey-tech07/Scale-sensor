# How to run a weekly review report your team will read

**By the end you will have a one-page weekly report with the numbers, top themes, bugs, real quotes and next steps, plus one health metric you can track for months.**

**Time:** 30 min the first time, 15 min a week after · **Level:** Beginner · **You need:** a week of tagged reviews from [tutorial 02](02-analyze-app-store-customer-reviews.md) · **Last reviewed:** December 2026

## What you will build

- A fixed one-page report that takes 15 minutes to fill each week
- The share of negative reviews over time, as your main health metric
- A top categories table and a bugs section with counts and versions
- A short list of next steps, each with an owner

```mermaid
flowchart LR
    A["Week of<br/>tagged reviews"] --> B["Numbers"]
    B --> C["Top<br/>categories"]
    C --> D["Bugs<br/>found"]
    D --> E["Quotes"]
    E --> F["Next steps<br/>with owners"]
```

## Step 1: Fix the week and the format

Pick one reporting week and never change it, for example Monday to Sunday in UTC. Use the same template every week, so readers know where to look. The [weekly review report template](../templates/weekly-review-report.md) has the sections below ready to fill.

| Section | Length |
|---|---|
| Numbers | 5 lines |
| Health metric trend | A 4-week table |
| Top categories | Top 5 rows |
| Bugs found | 1 to 3 items |
| Quotes | 3 to 5 short quotes |
| Next steps | 3 items, each with an owner |

**Done when:** the template is saved and the week boundaries are written at the top.

## Step 2: Fill in the numbers

Five numbers, nothing more:

| Number | How to calculate it |
|---|---|
| Reviews this week | Count of rows with a date inside the week |
| Average stars | Sum of stars / reviews |
| Negative share | Reviews with Negative sentiment / reviews |
| Replies sent | Reviews you replied to this week |
| Negative reviews answered | Negative reviews with a reply / negative reviews |

Show last week's value next to each one, so the change is obvious.

> [!IMPORTANT]
> Use the text-based sentiment from tutorial 02 for the negative share, not star ratings. Mis-taps and happy users who report bugs make star-based counts unreliable.

**Done when:** all five numbers are filled for this week and last week.

## Step 3: Track the negative share over time

The average rating moves slowly and hides problems. The share of negative reviews reacts within days of a bad release. Keep a running table, one row per week, and show the last four weeks in the report.

```text
negative share = negative reviews / all reviews in the week
```

A rising share for two weeks in a row is worth a sentence in the report, even if the average rating has not moved.

> [!TIP]
> Note releases in the same table. A jump in negative share in the week of a release points straight to [tutorial 03](03-find-bugs-in-reviews.md): check bug share for that version.

**Done when:** the four-week table is in the report with release weeks marked.

## Step 4: Show the top categories

List the five largest categories for the week with count and share. Leave Praise in: it shows what is working, and the team likes to see it.

If a category moved a lot since last week, add a one-line note ("Billing doubled after the price change on Tuesday"). Readers remember the explanation, not the number.

**Done when:** the top five categories are listed with counts, shares and any notes.

## Step 5: List the bugs found

For each bug group from tutorial 03, one line: symptom, version, count this week, and ticket status. Readers want to know two things: is it known, and is someone on it.

```text
Crash on PDF export | 5.1.0 | 14 reviews | fixed in 5.1.1, replies being updated
Freezes on login    | 5.1.0 |  5 reviews | ticket open, investigating
```

**Done when:** every bug group with more than a handful of reviews has a line and a status.

## Step 6: Add real quotes

Numbers convince, quotes move people. Pick three to five short quotes: at least one about the biggest problem, one feature request and one piece of praise. Copy the text exactly, shorten with "..." if needed, and add the stars and store.

Never include reviewer names, and drop any personal detail a reviewer typed into their review.

**Done when:** the report has three to five quotes that a reader could not have guessed from the numbers.

## Step 7: Write next steps with owners

End with no more than three next steps. Each one has an owner and a date to check back. A report without next steps gets read once and forgotten.

| Next step | Owner | Check on |
|---|---|---|
| Confirm export crash reports drop in 5.1.1 | Mobile lead | Next report |
| Edit replies to export reviewers now that 5.1.1 is live | Support | This week |
| Add "dark mode" to the request tally for planning | Product | End of month |

Share the report in the same place at the same time every week.

**Done when:** three next steps have owners, and the report is sent.

## Worked example

Example Studio's report for Example App, week of December 14 to 20, 2026. All numbers are invented.

**Negative share, last four weeks:**

| Week | Reviews | Negative | Negative share | Note |
|---|---|---|---|---|
| Nov 23 to 29 | 120 | 30 | 30 / 120 = 25.0% | |
| Nov 30 to Dec 6 | 132 | 31 | 31 / 132 = 23.5% | 5.1.0 released Dec 3 |
| Dec 7 to 13 | 150 | 54 | 54 / 150 = 36.0% | Export crash reports peak |
| Dec 14 to 20 | 128 | 35 | 35 / 128 = 27.3% | 5.1.1 fix released Dec 15 |

The jump from 23.5% to 36.0% followed the 5.1.0 release. The drop to 27.3% followed the fix, but the share is still above the 25.0% from before the release, so the report says "recovering, not recovered".

**Top categories this week (128 reviews):**

| Category | Reviews | Share |
|---|---|---|
| Praise | 51 | 51 / 128 = 39.8% |
| Crash or bug | 22 | 22 / 128 = 17.2% |
| Feature request | 18 | 18 / 128 = 14.1% |
| Billing | 9 | 9 / 128 = 7.0% |
| All others | 28 | 28 / 128 = 21.9% |

Check: 51 + 22 + 18 + 9 + 28 = 128.

**Negative reviews answered:** 30 of 35, so 30 / 35 = 85.7%.

## Try it yourself

An invented app has these three weeks. Calculate the negative share for each week and say whether things are improving.

| Week | Reviews | Negative |
|---|---|---|
| Week 1 | 80 | 20 |
| Week 2 | 95 | 19 |
| Week 3 | 110 | 33 |

<details>
<summary><strong>Show the answer</strong></summary>

- Week 1: 20 / 80 = 25.0%
- Week 2: 19 / 95 = 20.0%
- Week 3: 33 / 110 = 30.0%

Week 2 improved, but week 3 is the worst of the three. Note that week 3 also had the most reviews, so a raw count would show a jump either way, but the share tells you the mix got worse, not just the volume. The report should say "negative share up 10 points this week" and point to bug share by version for the cause.

</details>

## Common mistakes

- **Reporting only the average rating.** It hides a bad week for a long time. Fix: lead with negative share.
- **A different format every week.** Readers stop looking. Fix: use the same template and order.
- **Too many numbers.** Nobody reads a wall of metrics. Fix: five numbers, one trend table.
- **No next steps.** The report becomes a ritual. Fix: three steps, each with an owner.
- **Quotes with personal details.** Reports get forwarded. Fix: text only, no names.

## Checklist

- [ ] The reporting week is fixed and in UTC
- [ ] The report uses the same template every week
- [ ] Negative share is based on text sentiment and shown for four weeks
- [ ] Release weeks are marked in the trend table
- [ ] Bugs have a version, a count and a status
- [ ] Three to five quotes, no names
- [ ] Three next steps, each with an owner

## Official sources

- Apple: [Ratings, reviews, and responses](https://developer.apple.com/app-store/ratings-and-reviews/)
- Apple: [Respond to reviews](https://developer.apple.com/help/app-store-connect/monitor-ratings-and-reviews/respond-to-reviews/)
- Google: [View and analyze your app's ratings and reviews](https://support.google.com/googleplay/android-developer/answer/138230)
- Google: [Download and export monthly reports](https://support.google.com/googleplay/android-developer/answer/6135870)

---

[← Previous: How to reply to app reviews (with examples)](04-reply-to-app-reviews.md) · [All tutorials](README.md)

<sub>Want this done automatically? AI Review Sensor brings your App Store, Google Play and Google Business Profile reviews into one inbox, sorts them by sentiment, topic and intent, and drafts replies in your brand voice that nothing posts until you approve. [Start free](https://aireviewsensor.com/?utm_source=github&utm_medium=docs&utm_campaign=ai-review-sensor-tutorials), no credit card required.</sub>
