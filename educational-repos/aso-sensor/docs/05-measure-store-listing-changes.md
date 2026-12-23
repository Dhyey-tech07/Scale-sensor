# How to measure whether a store listing change worked

**By the end you will have a baseline conversion rate, a change log, and a repeatable way to judge whether a listing change helped, hurt or did nothing.**

**Time:** 30 min to set up, then a few weeks per test · **Level:** Intermediate · **You need:** access to App Store Connect and/or Play Console, the [listing change log](../templates/listing-change-log.csv), a calculator · **Last reviewed:** December 2026

## What you will learn

- How to calculate your store listing conversion rate
- Why you should change only one thing at a time
- When to use Apple's Product Page Optimization or Google Play's store listing experiments, and when you need a before and after comparison
- How long to wait, and how to keep a change log
- How to read a result honestly, including "we don't know yet"

```mermaid
flowchart LR
    A["Baseline<br/>conversion rate"] --> B["One change,<br/>one hypothesis"]
    B --> C{"Can the store<br/>test it?"}
    C -- Yes --> D["Run PPO or<br/>listing experiment"]
    C -- No --> E["Before and after,<br/>equal windows"]
    D --> F["Log and wait"]
    E --> F
    F --> G["Read result<br/>honestly"]
    G --> H["Keep, revert<br/>or retest"]
```

## Step 1: Measure your baseline conversion rate

Your store listing conversion rate is the share of people who saw your product page and installed:

```text
conversion rate = installs / product page views
```

In App Store Connect analytics, find product page views and downloads (or the conversion rate). In Play Console's store listing acquisition reports, find visitors and acquisitions. Menu names change, so look for those two numbers.

Record the rate for the last 28 days, **per store and per main country**. One blended number hides what is happening.

**Done looks like:** a baseline line in your change log, such as "App Store, US, last 28 days: 12,400 page views, 1,488 installs, 12.0%".

## Step 2: Write one hypothesis and change one thing

Write a one-line hypothesis first: what you will change, what you expect, and why.

```text
If we lead with the bills screenshot instead of the logo,
conversion rate will rise, because visitors see the core value sooner.
```

Then change **only that one thing**. If you change the title, icon and screenshots in the same week and installs rise, you will never know which change did it.

**Done looks like:** a hypothesis written in the change log, with exactly one field changing.

## Step 3: Choose how to test it

The stores' own tools split traffic between versions at the same time. Changes they cannot test need a before and after comparison.

| What you change | Apple App Store | Google Play |
|---|---|---|
| Icon | Product Page Optimization | Store listing experiment |
| Screenshots | Product Page Optimization | Store listing experiment |
| App preview video | Product Page Optimization | Not listed by Google as testable |
| Feature graphic | Not applicable | Store listing experiment |
| Descriptions | Before and after | Localized store listing experiment |
| Title, subtitle, keyword field | Before and after | Before and after |

**Done looks like:** you know whether your change gets a native test or a before and after comparison.

> [!TIP]
> A store test is always the stronger evidence. Both versions run at the same time, so seasonality, ads and press affect them equally. Use it whenever your change qualifies.

## Step 4: Set up the store's own test

**Apple Product Page Optimization (PPO)** lets you test up to three treatments against your original product page, with different app icons, screenshots and app previews. Key facts from Apple:

- One test at a time, for up to 90 days. You choose the share of people who see a treatment.
- New metadata in a treatment must be approved by App Review first. Alternate icons must be included in your app binary.
- You cannot change a test once it has started.
- The results show impressions, conversion rate, percent improvement and confidence level for each treatment.

**Google Play store listing experiments** let you test graphics and text on your store listing. Key facts from Google:

- You can run one default graphics experiment or up to five localized experiments at the same time.
- Default graphics experiments test the icon, feature graphic and screenshots. Localized experiments can also test descriptions, in the languages you choose.
- You choose the audience percentage, target metric and confidence level.

**Done looks like:** a running test, with its start date in your change log.

## Step 5: Wait long enough

Stopping too early is the most common mistake: a few days of data can show a big difference that vanishes with more traffic.

- **Store tests:** wait for the store's own verdict. Apple recommends waiting until at least one treatment is performing better or worse than the baseline with at least 90% confidence. Google Play shows when more data is needed.
- **Before and after:** compare **equal windows made of whole weeks** (for example, 28 days each), because weekdays and weekends behave differently. Our rule of thumb: at least two full weeks, longer for title and keyword changes, because rankings take time to settle.
- **Avoid noisy windows:** holidays, a big ad campaign, store featuring or a major release in the middle of a window all distort the comparison.

**Done looks like:** your end date is set before you start, and you do not peek and stop early.

> [!WARNING]
> Changing your title or keywords changes **which searches you appear in**, so page views can move as much as conversion rate. For those changes, watch page views, installs and conversion rate together.

## Step 6: Log every change

Write every listing change in the [listing change log](../templates/listing-change-log.csv) the day you make it. A filled row looks like this:

```csv
date,store,field_changed,before,after,reason,page_views_before_28d,installs_before_28d,page_views_after_28d,installs_after_28d,result
2026-11-02,App Store,Keyword field,"89 bytes, 3 useful words","100 bytes, 15 words",More searches find us,12400,1488,14800,1850,Keep: CR 12.0% to 12.5%
```

Log outside events too (ad campaigns, featuring, price changes, big releases). They are the first suspects when a number moves.

**Done looks like:** every change you have made in the last 90 days has a row.

## Step 7: Read the result honestly

When the window ends, calculate and write down:

| Question | How |
|---|---|
| Absolute change | new rate minus old rate, in percentage points |
| Relative change | (new rate - old rate) / old rate |
| Is it confident? | For store tests, the store's confidence level. For before and after, at least whole, equal, quiet windows |
| What else changed? | Check your log for ads, featuring, releases, holidays |
| Decision | Keep, revert, or retest |

There are three honest outcomes: it helped, it hurt, or **you don't know yet**. If you don't know, you may keep the change if you prefer it, but do not claim a win.

**Done looks like:** a result and a decision in the change log, with any doubts written down.

## Worked example

**Before and after: keyword field change.** Example Studio rewrote Example App's keyword field (see [tutorial 03](03-fill-the-apple-keyword-field.md)) and compared 28 days before with 28 days after. No ads, featuring or releases happened in either window.

| Window | Product page views | Installs | Conversion rate |
|---|---:|---:|---:|
| 28 days before | 12,400 | 1,488 | 1,488 / 12,400 = **12.0%** |
| 28 days after | 14,800 | 1,850 | 1,850 / 14,800 = **12.5%** |

- Page views: 14,800 / 12,400 = 1.194, so **+19.4%**.
- Installs: 1,850 / 1,488 = 1.243, so **+24.3%**.
- Conversion rate: +0.5 points absolute, (12.5 - 12.0) / 12.0 = **+4.2%** relative.

Honest reading: the change mainly brought **more visitors**, which is what a keyword change should do, and conversion rate barely moved. Decision: keep.

**Store test: Product Page Optimization on screenshots.**

| Version | Conversion rate | Improvement vs original | Confidence |
|---|---:|---:|---:|
| Original (logo first) | 9.8% | | |
| Treatment A (bills screenshot first) | 10.6% | (10.6 - 9.8) / 9.8 = **+8.2%** | 93% |
| Treatment B (dark theme) | 9.5% | (9.5 - 9.8) / 9.8 = **-3.1%** | 61% |

Treatment A passed Apple's 90% confidence guideline, so Example Studio applied it. Treatment B's 61% is not enough to say it is worse: the honest reading is "no conclusion".

## Try it yourself

Example Studio changed its white noise app's Google Play short description on December 1. In the 28 days before: 8,000 store listing visitors, 640 installs. In the 28 days after: 11,000 visitors, 990 installs. The change log also shows a paid campaign starting December 10, and the after window includes holidays.

Calculate both conversion rates and the relative change. Did the short description work?

<details>
<summary><strong>Show the answer</strong></summary>

- Before: 640 / 8,000 = **8.0%**
- After: 990 / 11,000 = **9.0%**
- Absolute change: +1.0 point. Relative change: (9.0 - 8.0) / 8.0 = **+12.5%**

Honest reading: **we don't know.** The campaign and the holidays could each change who visits and how they convert, so this comparison cannot separate the short description's effect.

Better next step: test descriptions with a localized store listing experiment, so both versions run at the same time and outside events affect them equally.

</details>

## Common mistakes

- **Changing several things at once.** You cannot tell what worked. Fix: one change per test.
- **Stopping as soon as the number looks good.** Early differences often vanish. Fix: wait for the store's confidence verdict or your planned end date.
- **Comparing unequal windows.** Ten weekdays against two weekends is not a fair test. Fix: equal windows of whole weeks.
- **Ignoring outside events.** Ads, featuring and holidays move numbers too. Fix: log them and check the log first.
- **Calling every result a win.** It erodes trust in your tests. Fix: write "no conclusion" when that is the truth.

## Checklist

- [ ] I recorded a baseline conversion rate per store and main country
- [ ] My test has one written hypothesis and changes one thing
- [ ] I used PPO or a store listing experiment when the change qualified
- [ ] My before and after windows are equal, whole weeks and free of known noise
- [ ] Every change, and every outside event, is in my change log
- [ ] I wrote the absolute change, relative change, confidence and decision
- [ ] I was willing to write "no conclusion"

## Official sources

- Apple: [Product page optimization](https://developer.apple.com/app-store/product-page-optimization/)
- Apple: [Creating your product page](https://developer.apple.com/app-store/product-page/)
- Google: [Run A/B tests on your store listing](https://support.google.com/googleplay/android-developer/answer/6227309)
- Google: [Best practices for your store listing](https://support.google.com/googleplay/android-developer/answer/13393723)

---

[← Previous: How to plan app store screenshots that convert](04-screenshots-that-convert.md) · [All tutorials](README.md)

<sub>Want this done automatically? ASO Sensor tracks your keyword ranks on the App Store and Google Play, flags your competitors' listing changes as they ship, and links each update you make to what happened next in rankings. [Start free](https://asosensor.com/?utm_source=github&utm_medium=docs&utm_campaign=aso-sensor-tutorials).</sub>
