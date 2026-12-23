<div align="center">

<img src="assets/banner.svg" alt="App Review Analysis Guide, a free guide by Scale Sensor" width="100%" />

# App Review Analysis Guide

**Turn App Store and Google Play reviews into bug reports, product decisions and better ratings.**

Free guides, templates, reply examples and an open-source review sorter for app developers, product managers and support teams.

[![License: CC BY 4.0](https://img.shields.io/badge/docs-CC%20BY%204.0-blue.svg)](LICENSE-DOCS)
[![License: MIT](https://img.shields.io/badge/code-MIT-green.svg)](LICENSE)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![Last reviewed](https://img.shields.io/badge/last%20reviewed-Dec%202026-informational.svg)](#accuracy-and-sources)

[Start here](#start-here) · [Guides](#the-learning-path) · [Review categories](#a-simple-review-category-system) · [Reply best practices](#review-response-best-practices) · [Free tool](#free-tool-review-sorter) · [Templates](#templates)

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
| **1** | Read [guide 02: how to analyze negative reviews](guides/02-negative-reviews.md) |
| **2** | Tag ten reviews from the [practice file](sample-data/reviews-sample.csv) using the [tagging sheet](templates/review-tagging-template.csv) |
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

| # | Guide | You will learn | Time |
|---|---|---|---|
| 01 | [Collecting your reviews](guides/01-collecting-reviews.md) | Where reviews live on each store, and how to export them | 6 min |
| 02 | [How to analyze negative reviews](guides/02-negative-reviews.md) | Reading critical reviews calmly and extracting the real problem | 8 min |
| 03 | [Finding recurring complaints](guides/03-recurring-complaints.md) | Grouping, counting and ranking themes | 8 min |
| 04 | [Identifying bugs through reviews](guides/04-bugs-from-reviews.md) | Linking complaints to app versions, devices and releases | 8 min |
| 05 | [Understanding customer sentiment](guides/05-customer-sentiment.md) | Why text matters more than stars, and how to track it | 7 min |
| 06 | [Review response best practices](guides/06-reply-best-practices.md) | What to say, what never to say, and when not to reply | 8 min |
| 07 | [Store rules for replies](guides/07-store-reply-rules.md) | Apple and Google requirements, limits and permissions | 6 min |
| 08 | [Handling spam and abusive reviews](guides/08-spam-and-abuse.md) | Reporting reviews through the store, the right way | 5 min |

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

## Free tool: `review-sorter`

A small, dependency-free Python script that reads an exported reviews file and sorts every review into categories you control.

> [!NOTE]
> **In development.** The tool is being built in the open. The output below shows what it will print. Watch or star this repository to see it land.

```bash
git clone https://github.com/ScaleSensor/app-review-analysis-guide.git
cd app-review-analysis-guide
python tools/review-sorter/review_sorter.py sample-data/reviews-sample.csv
```

```text
Category           Reviews   Share   Avg stars
Crash or bug            42     28%        1.6
Feature request         31     21%        3.9
Billing                 18     12%        1.9
Praise                  37     25%        4.8
Other                   21     14%        3.2
-----------------------------------------------
Total                  149    100%        3.1
(sample data, invented reviews)
```

**What it does**

- Reads reviews from a CSV file (date, stars, text, app version)
- Sorts them using keyword rules in a simple file **you can edit**
- Shows counts, share and average stars per category
- Lists the top reviews in each category so you can read them

> [!NOTE]
> **Your data stays on your machine.** The tool only reads local files. It makes no network calls and sends nothing anywhere.

Requires Python 3.9 or newer. No packages to install.

## Templates

| Template | Use it for |
|---|---|
| [Review tagging sheet](templates/review-tagging-template.csv) | Tagging reviews by category, version and sentiment |
| [Reply examples](templates/reply-examples.md) | Ready-to-adapt replies for bugs, billing, requests and praise |
| [Weekly review report](templates/weekly-review-report.md) | A one page summary to share with your team |
| [Category rules](templates/category-rules.txt) | Starter keyword rules for the review sorter |

Works in Google Sheets, Excel and Numbers.

## Repository structure

```text
app-review-analysis-guide/
├── guides/              Step-by-step guides, read in order (01 to 08)
├── tools/
│   └── review-sorter/   Free open-source review sorter (Python, no dependencies)
├── templates/           Tagging sheet, reply examples, weekly report, category rules
├── sample-data/         Invented reviews for practice
├── assets/              Images used in this README
├── glossary.md          Every term in plain language
├── CONTRIBUTING.md      How to suggest fixes and improvements
├── LICENSE              MIT, for the code
└── LICENSE-DOCS         CC BY 4.0, for the guides and templates
```

## Accuracy and sources

Store rules change. Every guide links to the official page it is based on, and carries a "last reviewed" date.

**Found something out of date?** [Open an issue](../../issues/new). Corrections with a link to the official source get merged first.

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
- **New to open source?** Look for issues labelled `good first issue`.

Please read [CONTRIBUTING.md](CONTRIBUTING.md) first. Never include real reviewer names or personal details in an issue or pull request.

## The Scale Sensor Learning series

| Repository | Topic |
|---|---|
| [mobile-app-revenue-analytics](https://github.com/ScaleSensor/mobile-app-revenue-analytics) | Reading store revenue, commission, currency, ROAS and payback |
| [app-store-refund-management-guide](https://github.com/ScaleSensor/app-store-refund-management-guide) | How App Store refunds and Google Play chargebacks work, and how to monitor and prevent them |
| **app-review-analysis-guide** (you are here) | Finding bugs, complaints and sentiment in reviews, and replying well |
| [mobile-app-aso-checklist](https://github.com/ScaleSensor/mobile-app-aso-checklist) | Title, keywords, screenshots, ratings and store listing conversion |

## Want this done automatically?

This repository teaches you how to do it by hand. **[AI Review Sensor](https://aireviewsensor.com/?utm_source=github&utm_medium=readme&utm_campaign=app-review-analysis-guide)** handles the sorting and the replying for you.

It brings your App Store, Google Play and Google Business Profile reviews into one inbox. It sorts every review by sentiment, topic and intent, groups recurring issues and feature requests, and drafts replies in your brand voice and the reviewer's own language. By default nothing is posted until you approve it, and if you turn on auto-send, a reply only goes out when it passes your rules and the daily limit you set.

**Turn app reviews into growth.** [Start free](https://aireviewsensor.com/?utm_source=github&utm_medium=readme&utm_campaign=app-review-analysis-guide), no credit card required.

## License

- **Guides and templates:** [Creative Commons Attribution 4.0](LICENSE-DOCS). Share and adapt them freely, with credit.
- **Code (`tools/`):** [MIT License](LICENSE).

---

<div align="center">

Made by the team at **[Scale Sensor](https://scalesensor.com/?utm_source=github&utm_medium=readme&utm_campaign=app-review-analysis-guide)**: one platform for the whole app business.

<sub>App Store and Apple are trademarks of Apple Inc. Google Play is a trademark of Google LLC. This project is not affiliated with or endorsed by Apple or Google.</sub>

[Website](https://scalesensor.com) · [GitHub](https://github.com/ScaleSensor) · [LinkedIn](https://www.linkedin.com/company/scalesensor/) · [X](https://x.com/ScaleSensor)

</div>
