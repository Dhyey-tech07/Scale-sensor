# How to analyze App Store customer reviews

**By the end you will have every review tagged with a category and a text-based sentiment, and a ranked list of the themes your users mention most.**

**Time:** 25 min · **Level:** Beginner · **You need:** your reviews file from [tutorial 01](01-collect-your-app-reviews.md), a spreadsheet · **Last reviewed:** December 2026

## What you will learn

- How to choose a small set of categories that map to the teams who act on them
- How to tag reviews with keyword rules where the first match wins
- How to set sentiment from the text, not the stars, and how to spot mis-taps
- How to count and rank themes so the biggest problem rises to the top

```mermaid
flowchart LR
    A["reviews.csv"] --> B["Apply rules<br/>first match wins"]
    B --> C["Read text,<br/>set sentiment"]
    C --> D["Count and<br/>rank themes"]
    D --> E["Top 3<br/>to act on"]
```

## Step 1: Start with eight categories

Fewer categories means faster, more consistent tagging. Split one only when it grows too big to act on.

| Category | Typical signals | Usually goes to |
|---|---|---|
| Crash or bug | "crashes", "freezes", "error", "doesn't load" | Engineering |
| Performance | "slow", "laggy", "battery", "takes forever" | Engineering |
| Login or account | "can't log in", "password", "account" | Support and engineering |
| Billing | "charged", "refund", "subscription", "price" | Support and finance |
| Ads | "too many ads" | Product |
| Usability | "confusing", "can't find", "hard to use" | Design and product |
| Feature request | "please add", "wish it had", "would be great if" | Product |
| Praise | "love it", "works great", "best" | Marketing and the team |

Anything that matches nothing goes to **Other**. If Other grows past about one in ten reviews, read those reviews and add a rule.

**Done when:** you have a `category` column next to `text` in your sheet.

## Step 2: Write keyword rules in a fixed order

A rule is a category plus the words that trigger it. You check the rules from top to bottom, and **the first rule that matches wins**. Order matters because many reviews mention two things.

```text
1. Billing          : charged, refund, subscription, price, payment, trial
2. Login or account : log in, login, sign in, password, account
3. Crash or bug     : crash, freeze, error, doesn't load, bug, broken
4. Performance      : slow, lag, battery, takes forever
5. Ads              : ads
6. Usability        : confusing, can't find, hard to use
7. Feature request  : please add, wish, would be great if
8. Praise           : love, great, best, thank
```

Why this order: specific topics (billing, login) come before generic words like "error". Praise comes last, so "great app but it crashes" lands in Crash or bug, not Praise. Feature request comes before Praise, so "great app, please add dark mode" lands in Feature request.

The [category rules file](../templates/category-rules.txt) has a longer starter keyword list you can copy and edit. It lists Crash or bug first. Either order works if you write it down and keep Praise last, but with Crash or bug first, "Login page shows an error" lands in Crash or bug instead of Login or account. Pick the order once and keep it.

> [!WARNING]
> Short keywords match inside other words. "ads" matches "loads" and "downloads", and "lag" matches "flag". Match whole words where your tool allows it, or check a sample of every short rule by hand.

**Done when:** your rules are written down in order, so anyone on the team tags the same review the same way.

## Step 3: Tag every review

In a spreadsheet, one formula can apply the rules in order. For example, with the review text in column F:

```text
=IFS(
  REGEXMATCH(LOWER(F2), "charged|refund|subscription|price|payment|trial"), "Billing",
  REGEXMATCH(LOWER(F2), "log in|login|sign in|password|account"), "Login or account",
  REGEXMATCH(LOWER(F2), "crash|freeze|error|doesn't load|bug|broken"), "Crash or bug",
  TRUE, "Other")
```

Add the remaining rules in the same order before the final `TRUE`. `REGEXMATCH` works in Google Sheets. In other spreadsheets, use a search function for each rule. Use the [review tagging template](../templates/review-tagging-template.csv) to keep the columns consistent.

**Done when:** every row has a category, and you have read at least ten rows to check the rules did what you expected.

## Step 4: Set sentiment from the text

Stars and text often disagree. Add a `sentiment` column with three values, set by reading the text:

| Sentiment | Use it when the text... | Example |
|---|---|---|
| Positive | Only praises | "Love the new widgets!" |
| Mixed | Praises and complains, or makes a request | "Great app but it crashes on export." |
| Negative | Only complains | "Charged twice this month." |

Two patterns to watch for:

- **High stars, bug text.** A 5 star review that reports a crash is a bug report. Tag it Crash or bug and Mixed.
- **Low stars, happy text.** A 1 star review that says "best app ever" is probably a mis-tap. Keep it, tag it Praise and Positive, and add `mis-tap` in a notes column.

> [!IMPORTANT]
> Count negative reviews by sentiment, not by stars. The share of negative reviews is a better health metric than the average rating alone, because it is not thrown off by mis-taps or by happy users who still report problems.

**Done when:** every row has a sentiment, and mis-taps are noted.

## Step 5: Count and rank themes

Build a small summary: for each category, the number of reviews, the share of all reviews and the average stars. Sort by count, largest first. When two categories tie, put the one with the lower average stars first, because it is hurting your rating more.

```text
share     = reviews in category / all reviews
avg stars = sum of stars in category / reviews in category
```

**Done when:** you have a ranked table and can name the top three themes out loud.

## Step 6: Turn the top themes into actions

For each of the top three non-praise themes, write one line: what users say, how many said it, and who owns the next step. Read five or six reviews in each theme before you write the line. The count tells you where to look. The text tells you what to fix.

**Done when:** each top theme has an owner and a next step.

## Worked example

Twenty invented reviews of Example App by Example Studio, tagged with the rules above in order.

| # | Stars | Review text | Category | Sentiment |
|---|---|---|---|---|
| 1 | 1 | Crashes every time I open the camera screen. | Crash or bug | Negative |
| 2 | 5 | Love it, works great every day. | Praise | Positive |
| 3 | 2 | Charged twice for my subscription this month. | Billing | Negative |
| 4 | 1 | App freezes after the latest update. | Crash or bug | Negative |
| 5 | 4 | Great app but please add dark mode. | Feature request | Mixed |
| 6 | 1 | Can't log in since yesterday, keeps saying wrong code. | Login or account | Negative |
| 7 | 5 | Great app but it crashes when I export a PDF. | Crash or bug | Mixed |
| 8 | 3 | Too many ads, one after every screen. | Ads | Negative |
| 9 | 1 | Best app ever, I use it daily! | Praise (mis-tap) | Positive |
| 10 | 2 | So slow to load my files. | Performance | Negative |
| 11 | 1 | Where is the export button? Can't find it. | Usability | Negative |
| 12 | 5 | Works great, thank you to the team. | Praise | Positive |
| 13 | 1 | Crashes on startup on my tablet. | Crash or bug | Negative |
| 14 | 2 | I want a refund, the trial converted without warning. | Billing | Negative |
| 15 | 4 | Would be great if it synced with my calendar. | Feature request | Mixed |
| 16 | 1 | Battery drains fast since version 4.2. | Performance | Negative |
| 17 | 3 | Confusing menus, hard to use. | Usability | Negative |
| 18 | 1 | Error when I try to save, lost my notes. | Crash or bug | Negative |
| 19 | 5 | Love the new widgets! | Praise | Positive |
| 20 | 2 | Password reset email never arrives. | Login or account | Negative |

Ranked themes:

| Rank | Category | Reviews | Share | Avg stars |
|---|---|---|---|---|
| 1 | Crash or bug | 5 | 25% | (1+1+5+1+1) / 5 = 1.8 |
| 2 | Praise | 4 | 20% | (5+1+5+5) / 4 = 4.0 |
| 3 | Login or account | 2 | 10% | (1+2) / 2 = 1.5 |
| 4 | Performance | 2 | 10% | (2+1) / 2 = 1.5 |
| 5 | Billing | 2 | 10% | (2+2) / 2 = 2.0 |
| 6 | Usability | 2 | 10% | (1+3) / 2 = 2.0 |
| 7 | Feature request | 2 | 10% | (4+4) / 2 = 4.0 |
| 8 | Ads | 1 | 5% | 3.0 |

Check the totals: 5 + 4 + 2 + 2 + 2 + 2 + 2 + 1 = 20 reviews.

Now compare stars and sentiment. By stars, 12 reviews are negative (8 one-star plus 4 two-star). By text, 13 are negative. The difference: review 9 is 1 star but positive (a mis-tap), so 12 - 1 = 11, and reviews 8 and 17 are 3 star but negative in text, so 11 + 2 = 13. Review 7 is 5 star and reports a crash. The star count alone would have missed three real problems.

## Try it yourself

Tag these five invented reviews with the rules in Step 2, in order. Give a category and a sentiment for each.

1. 5 stars: "Love it but the price went up again."
2. 2 stars: "Login page shows an error."
3. 4 stars: "Wish it had a widget."
4. 1 star: "Never downloads my playlist."
5. 3 stars: "Great, but please add folders."

<details>
<summary><strong>Show the answer</strong></summary>

1. **Billing, Mixed.** "price" matches rule 1 before "love" reaches rule 8.
2. **Login or account, Negative.** "login" matches rule 2 before "error" reaches rule 3.
3. **Feature request, Mixed.** "wish" matches rule 7.
4. **Other, Negative** with whole-word matching, and **Ads** (wrong) with plain substring matching, because "downloads" contains "ads". Either way, read it: it describes something that does not work, so move it to Crash or bug by hand and consider adding "doesn't download" or "never downloads" to rule 3.
5. **Feature request, Mixed.** "please add" matches rule 7 before "great" reaches rule 8.

</details>

## Common mistakes

- **Too many categories on day one.** Tagging slows down and two people tag differently. Fix: start with eight and split later.
- **Rules in no particular order.** The same review gets different tags on different days. Fix: write the order down and keep Praise last.
- **Trusting stars for sentiment.** Mis-taps and happy bug reporters skew the picture. Fix: set sentiment from the text.
- **Deleting mis-taps.** They are still real ratings in the store. Fix: keep them and note them.
- **Ranking by count only.** A small theme with very low stars can matter more. Fix: break ties by average stars, then read the text.

## Checklist

- [ ] I use eight categories plus Other
- [ ] My keyword rules are written in a fixed order, with Praise last
- [ ] I checked short keywords for false matches
- [ ] Every review has a category and a text-based sentiment
- [ ] Mis-taps are noted, not deleted
- [ ] I have a ranked theme table and an owner for each top theme

## Official sources

- Apple: [Ratings, reviews, and responses](https://developer.apple.com/app-store/ratings-and-reviews/)
- Apple: [Customer Reviews in the App Store Connect API](https://developer.apple.com/documentation/appstoreconnectapi/customer-reviews)
- Google: [View and analyze your app's ratings and reviews](https://support.google.com/googleplay/android-developer/answer/138230)
- Google: [Reply to Reviews](https://developers.google.com/android-publisher/reply-to-reviews)

---

[← Previous: How to collect your App Store and Google Play reviews in one place](01-collect-your-app-reviews.md) · [All tutorials](README.md) · [Next: How to find bugs in your reviews before they hurt your rating →](03-find-bugs-in-reviews.md)

<sub>Want this done automatically? AI Review Sensor brings your App Store, Google Play and Google Business Profile reviews into one inbox, sorts them by sentiment, topic and intent, and drafts replies in your brand voice that nothing posts until you approve. [Start free](https://aireviewsensor.com/?utm_source=github&utm_medium=docs&utm_campaign=ai-review-sensor-tutorials), no credit card required.</sub>
