<div align="center">

<img src="assets/banner.svg" alt="App Review Analysis Guide, a free guide by Scale Sensor" width="100%" />

# App Review Analysis Guide

**Turn App Store and Google Play reviews into bug reports, product decisions and better ratings.**

Free step-by-step tutorials, worked examples and templates for app developers, product managers and support teams.

[![Tutorials](https://img.shields.io/badge/tutorials-5-4f47e3.svg)](docs/README.md)
[![Templates](https://img.shields.io/badge/templates-4-0e8f63.svg)](#templates)
[![Last reviewed](https://img.shields.io/badge/last%20reviewed-Dec%202026-informational.svg)](#accuracy-and-sources)

[Start here](#start-here) · [Tutorials](#the-learning-path) · [Review categories](#a-simple-review-category-system) · [Reply best practices](#review-response-best-practices) · [Templates](#templates)

</div>

---

## Why this exists

Your reviews are the largest free user research study you will ever run. Every day, real users tell you what crashed, what confused them, what they love and what they would pay for.

**Most teams only read them when the rating drops.** By then the same bug has been reported fifty times, and the users who reported it are gone.

This repository shows you how to read reviews systematically: sort them, find the recurring problems, catch bugs early, measure sentiment and reply in a way that wins users back.

> [!TIP]
> Part of the **Scale Sensor Learning series**: free, practical guides to growing an app business.

## Who this is for

| You are... | You will learn how to... |
|---|---|
| **An indie developer** | Find the bugs and requests that matter in a few minutes a week |
| **A product manager** | Turn review themes into a prioritized, evidence-backed roadmap |
| **A support team** | Reply faster, more consistently and within each store's rules |
| **A QA or engineering lead** | Catch a broken release from reviews before the crash reports pile up |
| **A founder** | Understand how users feel about the product, in their own words |

## What you will be able to do

- [x] Analyze **negative reviews** without getting lost in the noise
- [x] Find **recurring complaints** and rank them by how often they appear
- [x] Spot **bugs** in reviews and link them to a specific app version
- [x] Measure **customer sentiment** over time, not just the star rating
- [x] Write **replies** that follow store rules and turn critics into fans

## Start here

New to this topic? Three steps, about 15 minutes.

| Step | Do this |
|:---:|---|
| **1** | Read [tutorial 02: how to analyze App Store customer reviews](docs/02-analyze-app-store-customer-reviews.md) |
| **2** | Tag ten of your own reviews with the [tagging sheet](templates/review-tagging-template.csv) |
| **3** | Reply to one of them with help from the [reply examples](templates/reply-examples.md) |

## The review loop

Reviews are only useful when they lead to action. This is the loop every guide in this repository supports.

```mermaid
flowchart LR
    A["Collect<br/>reviews"] --> B["Sort into<br/>categories"]
    B --> C["Find recurring<br/>problems"]
    C --> D["Fix and<br/>ship"]
    D --> E["Reply and<br/>close the loop"]
    E --> A
```

## The learning path

Five step-by-step tutorials. Each one has a worked example, an exercise with a hidden answer, a checklist and official sources.

| # | Tutorial | What you will get | Time |
|---|---|---|---|
| 01 | [How to collect your App Store and Google Play reviews in one place](docs/01-collect-your-app-reviews.md) | Have one CSV file that holds every App Store and Google Play review with the same six columns, ready to sort, count and share | 20 min |
| 02 | [How to analyze App Store customer reviews](docs/02-analyze-app-store-customer-reviews.md) | Have every review tagged with a category and a text-based sentiment, and a ranked list of the themes your users mention most | 25 min |
| 03 | [How to find bugs in your reviews before they hurt your rating](docs/03-find-bugs-in-reviews.md) | Have a per-version view of bug reviews, a simple rule for spotting a broken release, and one evidence-backed bug ticket your engineers can act on | 25 min |
| 04 | [How to reply to app reviews (with examples)](docs/04-reply-to-app-reviews.md) | Have a four-part reply structure, ready-to-edit examples for the most common review types, and a clear rule for what never to write | 20 min |
| 05 | [How to run a weekly review report your team will read](docs/05-weekly-review-report.md) | Have a one-page weekly report with the numbers, top themes, bugs, real quotes and next steps, plus one health metric you can track for months | 30 min |

[See all tutorials →](docs/README.md)

## A simple review category system

Start with a small set of categories. You can always split them later. These are common starting points for most apps:

| Category | Typical signals | Usually goes to |
|---|---|---|
| **Crash or bug** | "crashes", "freezes", "doesn't load", "error" | Engineering |
| **Performance** | "slow", "laggy", "battery", "takes forever" | Engineering |
| **Login or account** | "can't log in", "lost my account", "password" | Support and engineering |
| **Billing** | "charged", "refund", "subscription", "price" | Support and finance |
| **Ads** | "too many ads", "ads every minute" | Product |
| **Usability** | "confusing", "can't find", "hard to use" | Design and product |
| **Feature request** | "please add", "wish it had", "would be great if" | Product |
| **Praise** | "love it", "best app", "works great" | Marketing and the team |

> [!TIP]
> Tag each review with the **app version** it mentions. A category that jumps right after a release is almost always a bug.

## Sentiment: read the text, not just the stars

> [!IMPORTANT]
> Stars and text often disagree. A 5 star review that says "great app but it crashes on startup" is a bug report. A 1 star review that says "love it!" is probably a mis-tap.

| Signal | What it tells you |
|---|---|
| **Star rating** | Overall feeling, but easy to tap by mistake |
| **Review text** | The actual problem or praise. Trust this more |
| **Trend over time** | Whether things are improving after each release |
| **Share of negative reviews** | A better health metric than the average rating alone |

## Review response best practices

**Do**
- [x] Thank the user and **acknowledge the specific problem** they mentioned
- [x] Give a **clear next step**: an update that fixes it, a setting to try, or where to get help
- [x] Keep it **short, human and in the reviewer's language**
- [x] Reply to **low ratings and bug reports first** when you cannot answer everything
- [x] Reply again after you **ship the fix**. Users can update their review

**Don't**
- ✗ Copy and paste the same reply to everyone
- ✗ Argue, blame the user or get defensive in public
- ✗ Promise a feature or a date you are not sure about
- ✗ Ask for order numbers or personal details in a public reply
- ✗ Turn a reply into an ad or a promotion

## Store reply rules at a glance

| | Apple App Store | Google Play |
|---|---|---|
| **Who can reply** | Account Holder, Admin or Customer Support roles | Users with permission to reply to reviews |
| **Replies are** | Public. The customer is notified and can update their review | Public. The user can update their review |
| **Replies per review** | One response shown, which you can edit | One reply, which you can edit |
| **Length limit** | See Apple's current limit | About 350 characters through the API |
| **Content rules** | Respectful, on topic, no personal information, spam or marketing | Follow Google Play policies. Plain text recommended |
| **Via API** | App Store Connect API | Google Play Developer API (recent reviews with text) |

## 7 review mistakes that hurt your rating

1. **Reading reviews only when the rating drops.** By then the problem has been there for weeks.
2. **Counting stars, ignoring text.** The text tells you what to fix. The stars only tell you that something is wrong.
3. **Treating every review as equal.** Ten reports of the same crash matter more than one long complaint.
4. **Not linking reviews to versions.** Without the version, you can't tell an old bug from a new one.
5. **Generic replies.** Users can tell, and so can everyone reading your page.
6. **Never replying after the fix.** The best moment to win back a reviewer is right after you solve their problem.
7. **Replying to spam.** Report it through the store instead. A reply only draws attention to it.

## Templates

| Template | Use it for |
|---|---|
| [Review tagging sheet](templates/review-tagging-template.csv) | Tagging reviews by category, version and sentiment |
| [Category rules](templates/category-rules.txt) | Starter keyword rules for sorting reviews into categories |
| [Reply examples](templates/reply-examples.md) | Ready-to-adapt replies for bugs, billing, requests and praise |
| [Weekly review report](templates/weekly-review-report.md) | A one page summary to share with your team |

Works in Google Sheets, Excel and Numbers. Copy a file, then delete the example row.

## Repository structure

```text
ai-review-sensor/
├── README.md     This overview
├── docs/         Five step-by-step tutorials, read in order (01 to 05)
├── templates/    Review tagging sheet, Category rules, Reply examples, Weekly review report
└── assets/       The banner image
```

## Accuracy and sources

Store rules change. Every guide links to the official page it is based on, and carries a "last reviewed" date.

**Found something out of date?** Open an issue in this repository. Corrections with a link to the official source get merged first.

<details>
<summary><strong>Official sources used in this README</strong></summary>

- Apple: [Respond to reviews](https://developer.apple.com/help/app-store-connect/monitor-ratings-and-reviews/respond-to-reviews/)
- Apple: [Ratings, reviews, and responses](https://developer.apple.com/app-store/ratings-and-reviews/)
- Apple: [App Review Guidelines (section 5.6.1)](https://developer.apple.com/app-store/review/guidelines/)
- Apple: [Customer Reviews in the App Store Connect API](https://developer.apple.com/documentation/appstoreconnectapi/customer-reviews)
- Google: [Reply to Reviews](https://developers.google.com/android-publisher/reply-to-reviews)
- Google: [reviews.reply reference](https://developers.google.com/android-publisher/api-ref/rest/v3/reviews/reply)

</details>

## Contributing

Contributions are welcome, especially reply examples and category rules for different kinds of apps.

- **Spotted an error?** Open an issue with a link to the official source.
- **Have a better reply example?** Open a pull request. Use invented reviews only.
- **New to open source?** Look for issues labelled `good first issue`. Never include real reviewer names or personal details in an issue or pull request.

## The Scale Sensor Learning series

| Repository | Topic |
|---|---|
| [mobile-app-revenue-analytics](../revenue-sensor) | Reading store revenue, commission, currency, ROAS and payback |
| [app-store-refund-management-guide](../refund-sensor) | How App Store refunds and Google Play chargebacks work, and how to monitor and prevent them |
| **app-review-analysis-guide** (you are here) | Finding bugs, complaints and sentiment in reviews, and replying well |
| [mobile-app-aso-checklist](../aso-sensor) | Title, keywords, screenshots, ratings and store listing conversion |

## Want this done automatically?

This repository teaches you how to do it by hand. **[AI Review Sensor](https://aireviewsensor.com/?utm_source=github&utm_medium=readme&utm_campaign=app-review-analysis-guide)** handles the sorting and the replying for you.

It brings your App Store, Google Play and Google Business Profile reviews into one inbox. It sorts every review by sentiment, topic and intent, groups recurring issues and feature requests, and drafts replies in your brand voice and the reviewer's own language. By default nothing is posted until you approve it, and if you turn on auto-send, a reply only goes out when it passes your rules and the daily limit you set.

**Turn app reviews into growth.** [Start free](https://aireviewsensor.com/?utm_source=github&utm_medium=readme&utm_campaign=app-review-analysis-guide), no credit card required.

## License

- **Guides and templates:** Creative Commons Attribution 4.0. Share and adapt them freely, with credit.

---

<div align="center">

Made by the team at **[Scale Sensor](https://scalesensor.com/?utm_source=github&utm_medium=readme&utm_campaign=app-review-analysis-guide)**: one platform for the whole app business.

<sub>App Store and Apple are trademarks of Apple Inc. Google Play is a trademark of Google LLC. This project is not affiliated with or endorsed by Apple or Google.</sub>

[Website](https://scalesensor.com) · [GitHub](https://github.com/ScaleSensor) · [LinkedIn](https://www.linkedin.com/company/scalesensor/) · [X](https://x.com/ScaleSensor)

</div>
