# How to do keyword research for your app

**By the end you will have a scored list of 20 to 50 candidate keywords and a shortlist of the ones worth putting in your title, subtitle, keyword field and descriptions.**

**Time:** 45 min · **Level:** Beginner · **You need:** a phone with the App Store or Google Play, your app's reviews, the [keyword research template](../templates/keyword-research-template.csv) or any spreadsheet · **Last reviewed:** December 2026

## What you will learn

- Where to find keyword ideas for free: store search suggestions, competitors' wording and your users' own words
- How to score each keyword for relevance on a 1 to 5 scale
- Why specific phrases usually beat big generic words for a smaller app
- How to turn a long candidate list into a short, usable shortlist

```mermaid
flowchart LR
    S["5 to 10<br/>seed words"] --> A["Store search<br/>suggestions"]
    S --> B["Competitors'<br/>wording"]
    S --> C["Your users'<br/>reviews"]
    A --> L["20 to 50<br/>candidates"]
    B --> L
    C --> L
    L --> R["Score<br/>relevance 1 to 5"]
    R --> W["Check<br/>winnability"]
    W --> SL["Shortlist"]
```

## Step 1: Write your seed words

Open the [keyword research template](../templates/keyword-research-template.csv) or a blank sheet. Write 5 to 10 **seed words**: the plain words that describe what your app does, the problem it solves and who it is for. Think like a new user, not like your team.

For a budgeting app, seeds might be: budget, expense, money, bills, savings, spending.

Why: seeds are the starting point for every other source. Each seed will lead you to more specific phrases in the next steps.

**Done looks like:** 5 to 10 single words in the `keyword` column of your sheet.

## Step 2: Collect phrases from store search suggestions

On a phone, open the App Store search and type each seed slowly. Write down every relevant suggestion that appears as you type. Then do the same in Google Play. Try your seed with a letter after it ("budget a", "budget b") to see more suggestions.

Why: search suggestions are built from what people actually search for, so they show you real phrasing. They are free and come straight from the stores.

**Done looks like:** 10 to 25 new phrases, each tagged `suggestion` in the `source` column.

> [!TIP]
> Suggestions can differ by country and language. Research in the storefront you are optimizing for, and repeat this step for each country you localize into.

## Step 3: Collect generic words from competitors

Find 3 to 5 apps that solve the same problem as yours. Read their titles, subtitles, short descriptions and screenshot captions. Copy the **generic, descriptive words** they use ("expense tracker", "bill reminder"), never their brand names.

Why: competitors have often tested their wording already. Their descriptive words tell you how the category talks about itself.

| You may collect | You must not collect |
|---|---|
| Descriptive words: "spending tracker", "savings goal" | Another app's name |
| Feature words: "receipt scan", "shared budget" | Company names or trademarks |
| Audience words: "family", "students" | Celebrity names or other protected terms |

**Done looks like:** 5 to 15 more phrases tagged `competitor`, with no brand names anywhere in your list.

> [!WARNING]
> Apple does not allow competing app names, company names or unauthorized trademarks in keywords, and using another company's brand can get your listing rejected on either store. If a phrase contains a brand, delete it.

## Step 4: Collect your users' own words from reviews

Read your recent reviews and the reviews of the competitors from Step 3. Look for how people describe their problem in their own words: "I needed something for my paycheck budget", "great for splitting household bills". Write down the phrases that repeat.

Why: users often use different words from developers. A phrase that appears in several reviews is a phrase real people think in, and probably search with.

**Done looks like:** 5 to 10 phrases tagged `review`. You now have 20 to 50 candidates in total.

## Step 5: Score each keyword for relevance

Give every candidate a relevance score from 1 to 5. Ask one question: "If someone searched this and installed my app, would they get what they wanted?"

| Score | Meaning | Example (budgeting app) |
|:---:|---|---|
| 5 | Describes the main job of the app exactly | budget planner |
| 4 | Describes a real feature or a common use | bill reminder |
| 3 | Related, but the searcher may want something else | money |
| 2 | Loosely related, most searchers want another kind of app | finance |
| 1 | Not what the app does | crypto wallet |

Why: ranking for an irrelevant keyword brings page views that do not convert, and installs that churn. Relevance is the filter everything else depends on.

**Done looks like:** every row has a score in the `relevance_1_to_5` column. Delete anything scored 1.

## Step 6: Mark specific phrases and check winnability

Mark each candidate as **specific** (two or more words that describe a clear need, such as "paycheck budget") or **generic** (one broad word, such as "money").

Then check how hard each one looks. Search it in the store and look at the first screen of results. Score **winnability** from 1 to 3 using this rule of thumb (it is a manual estimate, not a store metric):

| Winnability | What you see on the first screen of results |
|:---:|---|
| 3 | Few apps that match the phrase closely, or apps with few ratings |
| 2 | A mix of strong and weak matches |
| 1 | Only large, well-rated apps that use the exact phrase in their title |

Why: a new or small app rarely ranks for the biggest generic words at first. Specific phrases have fewer competitors and are usually closer to a real need, so the people who search them convert better.

**Done looks like:** every row has a type in the `specific_or_generic` column and a winnability score (add a column for it, or write it in `notes`).

## Step 7: Choose your shortlist

Calculate a simple priority for each keyword:

```text
priority = relevance x winnability
```

Keep keywords with **relevance 4 or 5**, then sort by priority. From the top of that list:

| Where it goes | How many | Choose |
|---|---|---|
| Title | 1 phrase | The phrase that best describes the main job (usually relevance 5, even if competitive) |
| Apple subtitle / Google short description | 1 or 2 | The next most important phrases, as natural words |
| Apple keyword field | As many as fit | Remaining high-priority words, see [tutorial 03](03-fill-the-apple-keyword-field.md) |
| Google full description | Several | Remaining phrases, used naturally in sentences |

**Done looks like:** a shortlist of 10 to 20 keywords, each with its destination field in the `used_in` column.

## Worked example

Example Studio is researching keywords for its budgeting app, Example App. Here are 12 of its candidates (a real list would be longer).

| Keyword | Source | Relevance | Type | Winnability | Priority |
|---|---|:---:|---|:---:|:---:|
| paycheck budget | review | 5 | specific | 3 | 5 x 3 = **15** |
| bill reminder | review | 4 | specific | 3 | 4 x 3 = **12** |
| savings goal | suggestion | 4 | specific | 3 | 4 x 3 = **12** |
| household budget | review | 4 | specific | 3 | 4 x 3 = **12** |
| budget planner | suggestion | 5 | specific | 2 | 5 x 2 = **10** |
| expense tracker | suggestion | 5 | specific | 2 | 5 x 2 = **10** |
| spending tracker | competitor | 5 | specific | 2 | 5 x 2 = **10** |
| budget | seed | 5 | generic | 1 | 5 x 1 = **5** |
| money | seed | 3 | generic | 1 | 3 x 1 = 3 |
| finance | competitor | 2 | generic | 1 | 2 x 1 = 2 |
| crypto wallet | suggestion | 1 | specific | 2 | deleted (relevance 1) |
| invoice maker | competitor | 1 | specific | 2 | deleted (relevance 1) |

**Shortlist** (relevance 4 or 5, sorted by priority): paycheck budget (15), bill reminder (12), savings goal (12), household budget (12), budget planner (10), expense tracker (10), spending tracker (10), budget (5).

Decisions:

- **Title:** "budget planner". It scores only 10, but it names the main job of the app exactly (relevance 5) and contains the core word "budget".
- **Subtitle:** "Track spending and save money" covers "spending" and "save".
- **Keyword field:** paycheck, bill, reminder, goal, household, expense, tracker (single words, see tutorial 03).
- **Dropped:** "money" (relevance 3) and "finance" (relevance 2) are too broad to win and too vague to convert.

> [!NOTE]
> The scores are judgment calls, and that is fine. The point is to compare keywords against each other with the same rules, then revisit the list after you see real ranking data.

## Try it yourself

Example Studio's white noise app has these candidates. Calculate the priority for each, delete anything with relevance 1, and pick a shortlist of keywords with relevance 4 or 5.

| Keyword | Relevance | Winnability |
|---|:---:|:---:|
| sleep sounds | 5 | 1 |
| baby sleep noise | 4 | 3 |
| rain sounds for sleep | 5 | 2 |
| meditation | 2 | 1 |
| alarm clock | 1 | 2 |
| fan noise | 4 | 3 |

<details>
<summary><strong>Show the answer</strong></summary>

| Keyword | Priority | Keep? |
|---|:---:|---|
| baby sleep noise | 4 x 3 = 12 | Yes |
| fan noise | 4 x 3 = 12 | Yes |
| rain sounds for sleep | 5 x 2 = 10 | Yes |
| sleep sounds | 5 x 1 = 5 | Yes, but expect it to be hard |
| meditation | 2 x 1 = 2 | No, relevance below 4 |
| alarm clock | deleted | No, relevance 1 |

Shortlist in priority order: baby sleep noise, fan noise, rain sounds for sleep, sleep sounds. "Sleep sounds" is relevant enough for the title (it names the main job), even though its priority is low. The specific phrases are where a small app can win first.

</details>

## Common mistakes

- **Starting from your own vocabulary.** Internal feature names are rarely searched. Fix: start from store suggestions and review language.
- **Chasing only the biggest words.** A new app will not rank for "budget" in its first weeks. Fix: lead with specific phrases you can win.
- **Keeping irrelevant keywords because they are popular.** They bring page views that do not convert. Fix: delete anything below relevance 4 from the shortlist.
- **Copying competitor brand names.** It breaks store rules. Fix: copy descriptive words only.
- **Researching once and never again.** Search language changes. Fix: repeat this research every few months and after each major feature.

## Checklist

- [ ] I wrote 5 to 10 seed words in plain user language
- [ ] I collected phrases from store search suggestions on both stores
- [ ] I collected descriptive words from 3 to 5 competitors, with no brand names
- [ ] I collected phrases from my reviews and competitors' reviews
- [ ] Every candidate has a relevance score from 1 to 5
- [ ] Every candidate has a type and a winnability score
- [ ] My shortlist has 10 to 20 keywords, each with a destination field

## Official sources

- Apple: [Creating your product page](https://developer.apple.com/app-store/product-page/)
- Apple: [Platform version information](https://developer.apple.com/help/app-store-connect/reference/app-information/platform-version-information/)
- Apple: [App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/)
- Google: [Metadata policy](https://support.google.com/googleplay/android-developer/answer/9898842)
- Google: [Get discovered on Google Play search](https://support.google.com/googleplay/android-developer/answer/4448378)

---

[← Previous: How to write an app title and subtitle that get found](01-write-your-app-title-and-subtitle.md) · [All tutorials](README.md) · [Next: How to fill Apple's 100-byte keyword field →](03-fill-the-apple-keyword-field.md)

<sub>Want this done automatically? ASO Sensor tracks your keyword ranks on the App Store and Google Play, flags your competitors' listing changes as they ship, and links each update you make to what happened next in rankings. [Start free](https://asosensor.com/?utm_source=github&utm_medium=docs&utm_campaign=aso-sensor-tutorials).</sub>
