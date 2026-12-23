<div align="center">

<img src="assets/banner.svg" alt="Mobile App ASO Checklist, a free guide by Scale Sensor" width="100%" />

# Mobile App ASO Checklist

**A practical App Store Optimization checklist for the App Store and Google Play: get found in search, and turn more visitors into installs.**

Free checklists, guides, templates and an open-source listing checker for app developers, marketers and growth teams.

[![License: CC BY 4.0](https://img.shields.io/badge/docs-CC%20BY%204.0-blue.svg)](LICENSE-DOCS)
[![License: MIT](https://img.shields.io/badge/code-MIT-green.svg)](LICENSE)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![Last reviewed](https://img.shields.io/badge/last%20reviewed-Dec%202026-informational.svg)](#accuracy-and-sources)

[Start here](#start-here) · [The checklist](#the-aso-checklist) · [Field limits](#field-limits-at-a-glance) · [Guides](#the-learning-path) · [Free tool](#free-tool-listing-checker) · [Templates](#templates)

</div>

---

## Why this exists

Most installs start with a search. If your app does not appear for the words people type, it does not exist for them. And when it does appear, your icon, title and screenshots have about a second to earn the tap.

**App Store Optimization (ASO) is how you win both moments:** being found, and being chosen.

This repository is a no-nonsense ASO checklist built on what Apple and Google actually publish, plus guides that explain the why behind each item. No growth hacks, no guesses.

> [!TIP]
> Part of the **Scale Sensor Learning series**: free, practical guides to growing an app business.

## Who this is for

| You are... | You will learn how to... |
|---|---|
| **An indie developer** | Write a listing that gets found, without hiring an agency |
| **A marketer** | Choose keywords and plan listing tests with confidence |
| **A growth team** | Improve the conversion rate from store page view to install |
| **A product manager** | Keep the listing in sync with what the app really does |
| **An agency** | Audit a client's listing in minutes with a repeatable checklist |

## What you will be able to do

- [x] Write an **app title** that is clear, branded and searchable
- [x] Do **keyword research** and fill every character of your keyword fields
- [x] Plan **screenshots** that explain your app in a few seconds
- [x] Grow **ratings and reviews** the right way
- [x] Measure and improve **store listing conversion**

## Start here

New to this topic? Three steps, about 15 minutes.

| Step | Do this |
|:---:|---|
| **1** | Read the [field limits](#field-limits-at-a-glance) and check your current listing against them |
| **2** | Work through the [full checklist](checklist.md) for one store |
| **3** | Fix one item, and write it in the [listing change log](templates/listing-change-log.csv) |

## How the stores read your listing

```mermaid
flowchart LR
    subgraph apple ["Apple App Store"]
    A1["App name<br/>30 chars"] --> S1["Search"]
    A2["Subtitle<br/>30 chars"] --> S1
    A3["Keyword field<br/>100 bytes"] --> S1
    end
    subgraph google ["Google Play"]
    G1["Title<br/>30 chars"] --> S2["Search"]
    G2["Short description<br/>80 chars"] --> S2
    G3["Full description<br/>4,000 chars"] --> S2
    end
```

> [!TIP]
> **The big difference:** on the App Store, search focuses on your **name, subtitle and hidden keyword field**. On Google Play there is no keyword field, so your **title and descriptions** do that job.

## Field limits at a glance

| Field | Apple App Store | Google Play |
|---|---|---|
| **App name / title** | 30 characters | 30 characters |
| **Subtitle** | 30 characters | Not available |
| **Keyword field** | 100 bytes, hidden from users | Not available |
| **Short description** | Not available | 80 characters |
| **Promotional text** | 170 characters, can change without an update | Not available |
| **Description** | 4,000 characters | 4,000 characters |
| **Screenshots** | 1 to 10 per device size | 2 to 8 for phones (other device types vary) |

> [!WARNING]
> Limits change from time to time. Always confirm in App Store Connect or Play Console before you publish.

## The ASO checklist

Copy this into your project tracker and work through it before every listing update. A copy-ready version is in [checklist.md](checklist.md).

### 1. App title
- [ ] Your **brand name** is in the title
- [ ] The title includes **one or two words people actually search** for
- [ ] It fits the **30 character** limit and reads naturally
- [ ] No prices, rankings or claims like **"#1"** or **"Best"** (Google Play policy does not allow them in the title)
- [ ] No emoji, ALL CAPS words or repeated symbols on Google Play

### 2. Keyword research
- [ ] You listed **20 to 50 candidate keywords** from store search suggestions, competitors and your own users' words
- [ ] Each keyword is **relevant**: someone searching it would want your app
- [ ] You picked a mix of **specific phrases** you can rank for, not only big generic words
- [ ] You **never use another company's brand name** as a keyword

### 3. Apple keyword field
- [ ] Keywords are separated by **commas with no spaces**
- [ ] You do **not repeat words** already in your app name or subtitle
- [ ] You do **not include your app name or category**: Apple already indexes them
- [ ] Each keyword is **more than two characters**
- [ ] You used **all 100 bytes** (non-Latin characters can take more than one byte)

### 4. Descriptions
- [ ] The **first lines** explain what the app does and who it is for
- [ ] On Google Play, important keywords appear **naturally** in the short and full description
- [ ] No **keyword stuffing**: repeating words unnaturally can hurt you on Google Play
- [ ] No mentions of **the other platform** (for example "Android" in your App Store listing)

### 5. Screenshots
- [ ] The **first two screenshots** explain the main benefit on their own
- [ ] They **show the app in use**, not only a splash screen, logo or login page
- [ ] Each one has a **short caption** that is readable on a small phone
- [ ] They match **what the app does today**
- [ ] No **ranking or award claims** you can't back up (Google's guidance names "#1" and "Best of Play" as examples to avoid)

### 6. Ratings and reviews
- [ ] You ask for ratings **at a happy moment**, using the store's official in-app review prompt
- [ ] You **never offer rewards** for ratings or reviews
- [ ] You **reply** to negative reviews, especially ones about bugs
- [ ] You **fix the top complaint** before asking for more ratings

### 7. Store listing conversion
- [ ] You know your **conversion rate** (installs ÷ store page views)
- [ ] You **change one thing at a time** so you know what worked
- [ ] You use the stores' own tools to test: **Product Page Optimization** (Apple) and **store listing experiments** (Google Play)
- [ ] You wait long enough for **rankings to settle** before judging a change

## The learning path

| # | Guide | You will learn | Time |
|---|---|---|---|
| 01 | [App title optimization](guides/01-app-title.md) | Brand plus keywords, and what each store allows | 6 min |
| 02 | [Keyword research](guides/02-keyword-research.md) | Finding, judging and prioritizing keywords | 10 min |
| 03 | [The Apple keyword field](guides/03-apple-keyword-field.md) | Fitting the most value into 100 bytes | 7 min |
| 04 | [Descriptions that rank and convert](guides/04-descriptions.md) | Writing for people first and search second | 7 min |
| 05 | [Screenshot optimization](guides/05-screenshots.md) | Specs, storytelling and captions that work | 8 min |
| 06 | [Ratings and reviews](guides/06-ratings-and-reviews.md) | Asking at the right moment, within store rules | 6 min |
| 07 | [Store listing conversion](guides/07-listing-conversion.md) | Measuring and testing your product page | 8 min |
| 08 | [Localization](guides/08-localization.md) | Translating listings for new countries the right way | 7 min |

## 7 ASO mistakes that cost installs

1. **Stuffing the title with keywords.** It reads badly, converts badly and can get rejected.
2. **Wasting the keyword field.** Repeating words from your title or adding spaces after commas throws away characters.
3. **Targeting a competitor's brand.** It breaks store rules and can get your listing rejected.
4. **Chasing only the biggest keywords.** You will not rank for them yet. Start with specific phrases you can win.
5. **Screenshots that show nothing.** A logo and a slogan do not explain your app. Show it in use.
6. **Changing everything at once.** If installs go up or down, you will never know why.
7. **Judging a change after one day.** Rankings take time to settle. Give each change time before you decide.

## Free tool: `listing-checker`

A small, dependency-free Python script that checks your store listing against the published limits and common store rules, before you submit it.

> [!NOTE]
> **In development.** The tool is being built in the open. The output below shows what it will print. Watch or star this repository to see it land.

```bash
git clone https://github.com/ScaleSensor/mobile-app-aso-checklist.git
cd mobile-app-aso-checklist
python tools/listing-checker/listing_checker.py sample-data/listing-sample.json
```

```text
Apple App Store listing check
  ✓ App name            24 / 30 characters
  ✓ Subtitle            29 / 30 characters
  ✗ Keyword field       "photo,editor" repeats words already in your name
  ! Keyword field       spaces after commas waste 6 characters
  ✓ Description         1,505 / 4,000 characters

2 issues found. (sample listing, invented app)
```

**What it checks**

- Every field against its **character limit** (and the keyword field against 100 bytes)
- Keyword field **format**: commas, spaces, repeated words, words already in the name or subtitle
- Words that stores do not allow in titles, such as **ranking and price claims**
- Mentions of **the other platform** in your listing

> [!NOTE]
> **Your data stays on your machine.** The tool only reads a local file. It makes no network calls and sends nothing anywhere.

Requires Python 3.9 or newer. No packages to install.

## Templates

| Template | Use it for |
|---|---|
| [Keyword research sheet](templates/keyword-research-template.csv) | Collecting and scoring candidate keywords by relevance |
| [Listing planner](templates/listing-planner.md) | Drafting every field side by side, with limits |
| [Screenshot storyboard](templates/screenshot-storyboard.md) | Planning the message of each screenshot |
| [Listing change log](templates/listing-change-log.csv) | Recording what you changed and when, so you can measure it |

Works in Google Sheets, Excel and Numbers.

## Repository structure

```text
mobile-app-aso-checklist/
├── checklist.md           The full ASO checklist, ready to copy
├── guides/                Step-by-step guides, read in order (01 to 08)
├── tools/
│   └── listing-checker/   Free open-source listing checker (Python, no dependencies)
├── templates/             Keyword sheet, listing planner, screenshot storyboard, change log
├── sample-data/           Invented listings for practice
├── assets/                Images used in this README
├── glossary.md            Every term in plain language
├── CONTRIBUTING.md        How to suggest fixes and improvements
├── LICENSE                MIT, for the code
└── LICENSE-DOCS           CC BY 4.0, for the checklist, guides and templates
```

## Accuracy and sources

Store rules change. Every guide links to the official page it is based on, and carries a "last reviewed" date.

**Found something out of date?** [Open an issue](../../issues/new). Corrections with a link to the official source get merged first.

<details>
<summary><strong>Official sources used in this README</strong></summary>

- Apple: [App information reference](https://developer.apple.com/help/app-store-connect/reference/app-information/app-information/)
- Apple: [Platform version information](https://developer.apple.com/help/app-store-connect/reference/app-information/platform-version-information/)
- Apple: [Screenshot specifications](https://developer.apple.com/help/app-store-connect/reference/app-information/screenshot-specifications/)
- Apple: [App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/)
- Apple: [Ratings, reviews, and responses](https://developer.apple.com/app-store/ratings-and-reviews/)
- Google: [Metadata policy](https://support.google.com/googleplay/android-developer/answer/9898842)
- Google: [Best practices for your store listing](https://support.google.com/googleplay/android-developer/answer/13393723)
- Google: [Add preview assets to showcase your app](https://support.google.com/googleplay/android-developer/answer/9866151)
- Google: [Get discovered on Google Play search](https://support.google.com/googleplay/android-developer/answer/4448378)

</details>

## Contributing

Contributions are welcome, especially examples from different app categories and languages.

- **Spotted an error?** Open an issue with a link to the official source.
- **Have a better example?** Open a pull request. Use invented apps only.
- **New to open source?** Look for issues labelled `good first issue`.

Please read [CONTRIBUTING.md](CONTRIBUTING.md) first.

## The Scale Sensor Learning series

| Repository | Topic |
|---|---|
| [mobile-app-revenue-analytics](https://github.com/ScaleSensor/mobile-app-revenue-analytics) | Reading store revenue, commission, currency, ROAS and payback |
| [app-store-refund-management-guide](https://github.com/ScaleSensor/app-store-refund-management-guide) | How App Store refunds and Google Play chargebacks work, and how to monitor and prevent them |
| [app-review-analysis-guide](https://github.com/ScaleSensor/app-review-analysis-guide) | Finding bugs, complaints and sentiment in reviews, and replying well |
| **mobile-app-aso-checklist** (you are here) | Title, keywords, screenshots, ratings and store listing conversion |

## Want this done automatically?

This repository teaches you how to do it by hand. **[ASO Sensor](https://asosensor.com/?utm_source=github&utm_medium=readme&utm_campaign=mobile-app-aso-checklist)** does the tracking and measuring for you.

It tracks your keyword ranks on the App Store and Google Play, shows the keywords your competitors rank for and you don't, flags their title, subtitle and screenshot changes as they ship, and links each update you make to what happened next in rankings. Recommendations come with a confidence score, and nothing changes in your store listing until you approve it.

**Know what changed, what worked and what to do next.** [Start free](https://asosensor.com/?utm_source=github&utm_medium=readme&utm_campaign=mobile-app-aso-checklist).

## License

- **Checklist, guides and templates:** [Creative Commons Attribution 4.0](LICENSE-DOCS). Share and adapt them freely, with credit.
- **Code (`tools/`):** [MIT License](LICENSE).

---

<div align="center">

Made by the team at **[Scale Sensor](https://scalesensor.com/?utm_source=github&utm_medium=readme&utm_campaign=mobile-app-aso-checklist)**: one platform for the whole app business.

<sub>App Store and Apple are trademarks of Apple Inc. Google Play is a trademark of Google LLC. This project is not affiliated with or endorsed by Apple or Google.</sub>

[Website](https://scalesensor.com) · [GitHub](https://github.com/ScaleSensor) · [LinkedIn](https://www.linkedin.com/company/scalesensor/) · [X](https://x.com/ScaleSensor)

</div>
