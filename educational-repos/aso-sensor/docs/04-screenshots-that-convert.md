# How to plan app store screenshots that convert

**By the end you will have a screenshot storyboard for both stores: one message per screenshot, a real app screen behind each one, and captions that are readable on a phone.**

**Time:** 40 min · **Level:** Beginner · **You need:** your app on a device, your keyword shortlist from [tutorial 02](02-keyword-research-for-apps.md), the [screenshot storyboard template](../templates/screenshot-storyboard.md) · **Last reviewed:** December 2026

## What you will learn

- How many screenshots each store allows, and which ones people see first
- How to give each screenshot exactly one message
- Why the first two screenshots must explain the app on their own
- How to write captions that are readable on a small phone
- Which claims to keep out of your screenshots

```mermaid
flowchart LR
    A["List top<br/>benefits"] --> B["One message<br/>per screenshot"]
    B --> C["Order: best<br/>two first"]
    C --> D["Match each to<br/>a real app screen"]
    D --> E["Write short<br/>captions"]
    E --> F["Check claims<br/>and size"]
    F --> G["Storyboard<br/>ready"]
```

## Step 1: Check what each store allows

Screenshots are where a visitor decides whether your app is for them. Before you design anything, know the limits.

| | Apple App Store | Google Play |
|---|---|---|
| How many | 1 to 10 per device size | 2 to 8 for phones (other device types vary) |
| Seen first | The first one to three can appear in search results when no app preview is available, depending on orientation | Google asks you to prioritize real UI in the first three |
| Content | Images captured from your app's UI | Must demonstrate the actual in-app experience |
| Text on images | No length rule published | Taglines should take up no more than 20% of the image |
| Accessibility | Not covered in Apple's product page guidance | Alt text for each screenshot, 140 characters or less |

Google also highly recommends at least four screenshots, at a minimum of 1080 px, for apps that want to be eligible for promotion on Google Play. Exact sizes are in each store's specification pages (linked below).

**Done looks like:** you know how many screenshots you will make for each store and device size.

> [!NOTE]
> Limits and specifications change. Confirm them in App Store Connect and Play Console before you export final images.

## Step 2: List your top benefits, one per screenshot

Write down the five to eight things a new user gets from your app. Phrase each as a benefit ("never miss a bill"), not a feature name ("Bill Center 2.0"). Use your keyword shortlist: if people search "bill reminder", a screenshot about bills answers that search.

Then assign **one message per screenshot**. If a screenshot needs two sentences to explain, split it into two screenshots or cut one message.

Why: Apple's own guidance is to focus each screenshot on a main benefit or feature. A visitor scrolling quickly takes in one idea per image, not three.

**Done looks like:** a numbered list of messages, one per screenshot slot.

## Step 3: Put your two strongest messages first

Order the list so that screenshots 1 and 2 explain **what the app is and why it matters** without any help from the rest. Test this by covering everything except the first two: would a stranger know what the app does?

Why: on the App Store, the first one to three screenshots can appear right in the search results, before anyone opens your page. Many visitors never scroll past the first few images. Your best argument has to come first.

**Done looks like:** screenshot 1 shows the core job of the app, screenshot 2 shows the main reason to choose it.

> [!TIP]
> Screenshot 1 usually works best as the answer to your primary search phrase. If your title says "Budget Planner", screenshot 1 should show a budget being planned.

## Step 4: Show the app in use for every message

For each message, pick the real app screen that **proves** it. Use a screen with realistic (invented) data in it, not an empty state.

| Avoid | Use instead |
|---|---|
| Splash screen or logo | The main screen with data in it |
| Login or sign-up screen | The screen people see after they sign in |
| Settings screen | The feature the setting enables, in action |
| A screen from a feature you removed | Only what the app does today |

Why: both stores expect screenshots to show the actual app. A logo and a slogan explain nothing, and a screen that no longer exists leads to disappointed users and bad reviews.

**Done looks like:** every slot in your storyboard has a named app screen next to its message.

## Step 5: Write short, readable captions

Write one caption per screenshot that states its message. Keep captions short: a rule of thumb is about 3 to 6 words, or under 30 characters, so the text stays large enough to read on a small phone. Use a large font and a plain background behind the text.

On Google Play, keep taglines to no more than 20% of the image. On a 1080 x 1920 px portrait screenshot:

```text
total area     = 1080 x 1920 = 2,073,600 px
20% of area    = 2,073,600 x 0.20 = 414,720 px
full-width band = 414,720 / 1080 = 384 px tall
```

So a caption band across the full width should be no taller than 384 px.

**Done looks like:** every caption fits on one or two lines and you can read it on your smallest phone held at arm's length.

## Step 6: Remove claims you cannot back up

Read every caption and every badge. Remove ranking, award and performance claims. Google's guidance says not to suggest Google Play performance, ranking, accolades or awards in screenshots, and names words like "Best", "#1", "Top", "New", "Discount", "Sale" and "Million Downloads" as examples to avoid. It also asks you to avoid calls to action and time-sensitive text that will go out of date.

| Remove | Why |
|---|---|
| "#1 budget app" | Ranking claim |
| "Best of the year" | Award claim |
| "Download now!" | Call to action |
| "Holiday sale: 50% off Pro" | Promotion, and time-sensitive |

**Done looks like:** every caption describes what the app does, nothing about rank, price or awards.

> [!WARNING]
> Google Play states that failing its preview asset requirements can lead to removal or suspension. Apple reviews screenshots too. A claim you cannot prove is never worth that risk.

## Step 7: Build the storyboard and check it at real size

Fill in the [screenshot storyboard template](../templates/screenshot-storyboard.md): slot number, message, caption and screen shown. Use the notes column for the caption length and, for Google Play, the alt text. Then mock up the first two screenshots and view them on a real phone at actual size, in a search results context if you can.

**Done looks like:** a complete storyboard that your designer can build from without asking questions.

## Worked example

Example Studio's storyboard for Example App (name `Example App: Budget Planner`), planned for 6 phone screenshots so the same story works on both stores (Apple allows up to 10, Google Play up to 8 for phones).

| # | Message | App screen shown | Caption | Chars | Words |
|:---:|---|---|---|:---:|:---:|
| 1 | What the app does | Monthly budget with categories filled in | See where your money goes | 25 | 5 |
| 2 | Why choose it | Month plan on one screen | Plan your month on one screen | 29 | 6 |
| 3 | Bills | Bill list with due dates | Never miss a bill again | 23 | 5 |
| 4 | Goals | Savings goal progress bar | Save toward any goal | 20 | 4 |
| 5 | Receipts | Receipt being scanned | Scan receipts as you shop | 25 | 5 |
| 6 | Sharing | Shared household budget | Share a budget with family | 26 | 5 |

Checks:

- Every caption is under 30 characters (longest: 29) and 6 words or fewer.
- Screenshots 1 and 2 alone say: "a budget planner that shows where your money goes, on one screen".
- Captions 3 to 6 match shortlist keywords from tutorial 02: bill, goal, receipt, family.
- No caption contains a ranking, award, price or time-sensitive claim.
- Alt text example for screenshot 3 (Google Play): "Bill list showing three upcoming bills with due dates and amounts" (65 characters, under the 140 limit).

## Try it yourself

Example Studio's first draft for its white noise app has these screenshots. Find the problems and rewrite the storyboard.

| # | App screen | Caption |
|:---:|---|---|
| 1 | Logo on a dark background | Welcome to Example App |
| 2 | Sign-up screen | The #1 sleep app |
| 3 | Sound mixer | Mix rain, fan, ocean, thunder, birds and forty other sounds into your perfect sleep soundscape |
| 4 | Store page banner | Holiday sale: 50% off Pro |

<details>
<summary><strong>Show the answer</strong></summary>

Problems:

1. A logo explains nothing and is not the app in use.
2. A sign-up screen shows no value, and "#1" is a ranking claim.
3. The caption has 15 words, far too long to read on a phone, and carries several messages.
4. A sale banner is promotional, time-sensitive and not the app in use.

Rewrite:

| # | Message | App screen | Caption | Chars |
|:---:|---|---|---|:---:|
| 1 | What it does | Rain sound playing, timer visible | Fall asleep to rain | 19 |
| 2 | Why choose it | Sound library | Pick from 40 sounds | 19 |
| 3 | Mixing | Mixer with rain and fan sliders | Mix your own sleep sound | 24 |
| 4 | Timer | Timer fading out | Sound fades as you sleep | 24 |

Screenshots 1 and 2 now explain the app on their own, every caption is under 30 characters, and nothing claims a rank or a price. Only claim "40 sounds" if the app really has 40.

</details>

## Common mistakes

- **Leading with a logo or login screen.** It wastes the slots most people see. Fix: start with the core screen in use.
- **Several messages per screenshot.** Nobody reads them all. Fix: one message, one screenshot.
- **Tiny caption text.** Unreadable on a phone. Fix: 3 to 6 words, large font, check at real size.
- **Ranking and award claims.** Google names them as things to avoid. Fix: describe what the app does.
- **Outdated screens.** They mislead users. Fix: update screenshots whenever a shown screen changes.

## Checklist

- [ ] I know the screenshot count and specs for each store and device size
- [ ] Each screenshot has exactly one message
- [ ] Screenshots 1 and 2 explain the app on their own
- [ ] Every screenshot shows a real app screen in use, as it is today
- [ ] Every caption is short and readable on a small phone
- [ ] No ranking, award, price, call-to-action or time-sensitive claims
- [ ] Every Google Play screenshot has alt text of 140 characters or less

## Official sources

- Apple: [Creating your product page](https://developer.apple.com/app-store/product-page/)
- Apple: [Screenshot specifications](https://developer.apple.com/help/app-store-connect/reference/app-information/screenshot-specifications/)
- Apple: [App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/)
- Google: [Add preview assets to showcase your app](https://support.google.com/googleplay/android-developer/answer/9866151)
- Google: [Best practices for your store listing](https://support.google.com/googleplay/android-developer/answer/13393723)

---

[← Previous: How to fill Apple's 100-byte keyword field](03-fill-the-apple-keyword-field.md) · [All tutorials](README.md) · [Next: How to measure whether a store listing change worked →](05-measure-store-listing-changes.md)

<sub>Want this done automatically? ASO Sensor tracks your keyword ranks on the App Store and Google Play, flags your competitors' listing changes as they ship, and links each update you make to what happened next in rankings. [Start free](https://asosensor.com/?utm_source=github&utm_medium=docs&utm_campaign=aso-sensor-tutorials).</sub>
