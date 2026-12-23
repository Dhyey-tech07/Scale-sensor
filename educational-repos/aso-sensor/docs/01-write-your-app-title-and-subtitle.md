# How to write an app title and subtitle that get found

**By the end you will have a store-ready app name, Apple subtitle, Google Play title and Google Play short description, each checked against its limit and the store rules.**

**Time:** 20 min · **Level:** Beginner · **You need:** your app's brand name, a short list of search words (see [tutorial 02](02-keyword-research-for-apps.md)), a text editor · **Last reviewed:** December 2026

## What you will learn

- Why the title is the most valuable text on your store page, for search and for the tap
- The formula that works on both stores: **brand + one or two search words**
- How Apple's subtitle and Google Play's short description differ, and how to write each
- Which words Google Play does not allow in a title
- How to test a title by counting it, reading it aloud and seeing it on a small screen

```mermaid
flowchart LR
    A["Brand name"] --> C["Draft title<br/>max 30 chars"]
    B["1 or 2<br/>search words"] --> C
    C --> D{"Store rules<br/>OK?"}
    D -- No --> C
    D -- Yes --> E["Apple subtitle<br/>30 chars"]
    D -- Yes --> F["Google short<br/>description 80 chars"]
    E --> G["Read aloud<br/>and publish"]
    F --> G
```

## Step 1: Write down what your app does in one sentence

Before you count a single character, write one plain sentence: who the app is for and what it helps them do. For example: "Example App helps people who live paycheck to paycheck plan a monthly budget and see where their money goes."

Why: every field in this tutorial is a shorter version of that sentence. If you cannot write it, your title will drift into vague words like "smart" or "simple" that nobody searches for.

**Done looks like:** one sentence, under 25 words, with no adjectives that a competitor could also claim.

## Step 2: Pick one or two search words

Look at your keyword shortlist from [tutorial 02](02-keyword-research-for-apps.md). Choose the one or two words that are both highly relevant and describe the main job of the app. For a budgeting app that might be "budget planner". For a sleep app, "white noise".

Why: on the App Store, search reads your name, subtitle and hidden keyword field. On Google Play there is no keyword field, so your title and descriptions do that job. The title carries the most weight on both, so it should hold your most important search words.

**Done looks like:** one primary phrase of one or two words. Not five.

> [!TIP]
> If you have not done keyword research yet, use the words a new user would type to find an app like yours, not the words your team uses internally. "Expense tracker" beats "spend intelligence".

## Step 3: Draft the title as brand plus search words

Use this pattern, the same on both stores:

```text
<Brand>: <search words>
```

A colon or a hyphen works as the separator. Then count every character, including spaces and punctuation. Both stores allow **30 characters** for the app name (Apple) and title (Google Play).

| Draft | Characters | Verdict |
|---|---:|---|
| `Example App` | 11 | Fits, but has no search words. People who do not know the brand will not find it |
| `Example App - Budget Planner, Expense Tracker & Money Manager` | 61 | Twice the limit, and reads like a list |
| `Example App: Budget Planner` | 27 | Brand plus one clear phrase. Fits with 3 characters spare |

**Done looks like:** a title of 30 characters or fewer that contains your brand and your primary phrase, and nothing else.

## Step 4: Check the title against each store's rules

Google Play's metadata policy does not allow these in the title: ranking or performance words (such as "#1" or "Best"), price and promotion words (such as "free"), emoji, and ALL CAPS words that are not part of your brand. Apple asks for a simple, memorable name and does not allow other apps' or companies' names in your keywords.

| Check | Example that fails | Fix |
|---|---|---|
| Ranking or "best" claims | `BEST Budget App #1` | Remove the claim. Let ratings speak |
| Price or promotion words | `Budget Tracker FREE` | Remove "free". Pricing appears elsewhere on the page |
| Emoji or ALL CAPS | `BUDGET PLANNER` plus an emoji | Plain words, normal capitals |
| Another company's name | `Budget Planner for <rival>` | Never use a competitor's brand |

**Done looks like:** your title passes every row of that table.

> [!WARNING]
> A title that breaks Google Play's metadata policy can get your update rejected. It is not worth a few extra keywords.

## Step 5: Write the Apple subtitle with new words

The Apple **subtitle** (30 characters) appears below your app name throughout the App Store. Use it to add a benefit, and use **different words from your name**. Apple already reads the words in your name, so repeating them in the subtitle wastes space you could use for a second search phrase.

| Subtitle draft | Characters | Problem |
|---|---:|---|
| `Your money, sorted` | 18 | Pleasant, but "sorted" is not a search word, and 12 characters are unused |
| `Budget planner & bill tracker` | 29 | Repeats "budget" and "planner" from the name |
| `Track spending and save money` | 29 | New words, a clear benefit, fits |

**Done looks like:** a subtitle that a person would understand on its own and that adds at least one search word not in your name.

## Step 6: Write the Google Play short description

Google Play has no subtitle. Instead it has a **short description** of up to **80 characters**. Write it as one full sentence that a person would actually say, with your search words used naturally.

| Field | Apple subtitle | Google Play short description |
|---|---|---|
| Limit | 30 characters | 80 characters |
| Style | A short phrase | A full sentence |
| Repeat title words? | Avoid: wastes space | Natural repeats are fine, stuffing is not |

Example: `Track spending, set monthly budgets and see where your money goes each week.` (76 characters).

**Done looks like:** one sentence, 80 characters or fewer, that explains the main benefit and contains your primary phrase or a close variant.

## Step 7: Read it aloud and see it small

Say the title and subtitle out loud, as if you were telling a friend about the app. If it sounds like a list of tags, rewrite it. Then preview it on the smallest phone you support. Google notes that long titles may be shortened on some devices, so the brand and the primary phrase should come first.

Write your final versions into the [listing planner](../templates/listing-planner.md) so every field sits side by side with its limit.

**Done looks like:** a friend can repeat what your app does after hearing the title once.

## Worked example

Example Studio publishes a budgeting app called Example App. Here is the listing before and after this tutorial.

| Field | Before | Chars | After | Chars |
|---|---|---:|---|---:|
| Apple app name | `Example App` | 11 | `Example App: Budget Planner` | 27 |
| Apple subtitle | `Your money, sorted` | 18 | `Track spending and save money` | 29 |
| Google Play title | `BEST Budget App #1 FREE Tracker` | 31 | `Example App: Budget Planner` | 27 |
| Google Play short description | `The best way to manage money!` | 29 | `Track spending, set monthly budgets and see where your money goes each week.` | 76 |

How to check the counts: `Example App: Budget Planner` is "Example" (7) + space (1) + "App:" (4) + space (1) + "Budget" (6) + space (1) + "Planner" (7) = 27. The old Google title was 31 characters, so it was over the limit **and** broke the metadata policy three times ("BEST", "#1", "FREE").

Apple search words before: "example", "app", "your", "money", "sorted". After: "example", "app", "budget", "planner", "track", "spending", "save", "money". That is three useful search words gained (budget, planner, spending) without adding a single claim.

> [!NOTE]
> Character counts include spaces and punctuation. Limits change from time to time, so always confirm the final text in App Store Connect or Play Console before you publish.

## Try it yourself

Example Studio also makes a white noise app. Its current listing on both stores:

- Title: `Sleep Sounds BEST White Noise App FREE` (38 characters)
- Apple subtitle draft: `White noise to fall asleep fast` (31 characters)

Write a Google Play title, an Apple subtitle and a Google Play short description that fit the limits and follow the rules. The brand is "Example App" and the primary phrase is "white noise".

<details>
<summary><strong>Show the answer</strong></summary>

One good answer:

| Field | Text | Chars |
|---|---|---:|
| App name and Google Play title | `Example App: White Noise Sleep` | 30 |
| Apple subtitle | `Rain, fan and ocean sounds` | 26 |
| Google Play short description | `Gentle rain, fan and ocean sounds for better sleep, with a timer that fades out.` | 80 |

Why it works:

- The old title was 8 characters over the limit and used "BEST" and "FREE", which Google Play does not allow in titles.
- The old subtitle was 1 character over (31) and repeated "white noise", which is already in the name.
- The new subtitle adds three new search words (rain, fan, ocean) and repeats nothing from the name.
- The short description is a real sentence, exactly 80 characters.

</details>

## Common mistakes

- **Leaving search words out of the title.** A bare brand name only works for people who already know you. Fix: add one or two search words after the brand.
- **Stuffing the title.** Four keywords separated by commas reads badly and converts badly. Fix: one phrase, written the way a person would say it.
- **Repeating the name in the Apple subtitle.** It wastes up to 30 characters of search value. Fix: use new words that describe a benefit.
- **Promotional words on Google Play.** "Free", "Best", "#1" and emoji in the title break the metadata policy. Fix: remove them, every time.
- **Forgetting the other store.** Copying the Apple subtitle into Google Play's short description leaves 50 characters unused. Fix: write the short description as its own full sentence.

## Checklist

- [ ] My title is 30 characters or fewer and contains my brand
- [ ] My title contains one or two words people actually search for
- [ ] My Google Play title has no ranking, price or promo words, emoji or ALL CAPS
- [ ] My Apple subtitle is 30 characters or fewer and repeats no words from my name
- [ ] My Google Play short description is one natural sentence of 80 characters or fewer
- [ ] I read the title and subtitle aloud and checked them on a small screen
- [ ] I saved the final text in the listing planner

## Official sources

- Apple: [Creating your product page](https://developer.apple.com/app-store/product-page/)
- Apple: [App information reference](https://developer.apple.com/help/app-store-connect/reference/app-information/app-information/)
- Google: [Metadata policy](https://support.google.com/googleplay/android-developer/answer/9898842)
- Google: [Get discovered on Google Play search](https://support.google.com/googleplay/android-developer/answer/4448378)
- Google: [Best practices for your store listing](https://support.google.com/googleplay/android-developer/answer/13393723)

---

[All tutorials](README.md) · [Next: How to do keyword research for your app →](02-keyword-research-for-apps.md)

<sub>Want this done automatically? ASO Sensor tracks your keyword ranks on the App Store and Google Play, flags your competitors' listing changes as they ship, and links each update you make to what happened next in rankings. [Start free](https://asosensor.com/?utm_source=github&utm_medium=docs&utm_campaign=aso-sensor-tutorials).</sub>
