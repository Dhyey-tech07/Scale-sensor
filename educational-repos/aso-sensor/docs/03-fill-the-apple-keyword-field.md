# How to fill Apple's 100-byte keyword field

**By the end you will have a keyword field for App Store Connect that uses close to all 100 bytes, repeats nothing Apple already reads, and follows every format rule.**

**Time:** 25 min · **Level:** Intermediate · **You need:** your keyword shortlist from [tutorial 02](02-keyword-research-for-apps.md), your final app name and subtitle from [tutorial 01](01-write-your-app-title-and-subtitle.md), a text editor · **Last reviewed:** December 2026

## What you will learn

- What the keyword field is, and why it only exists on the App Store
- The format rules: commas, no spaces, singular words, each keyword longer than two characters
- Which words to leave out because Apple already reads them
- How to count **bytes**, not characters, including for non-Latin languages
- How to reclaim wasted space in an existing keyword field

```mermaid
flowchart LR
    A["Shortlist"] --> B["Remove words in<br/>name and subtitle"]
    B --> C["Remove app name,<br/>category, brands"]
    C --> D["Singular words,<br/>3+ characters"]
    D --> E["Join with commas,<br/>no spaces"]
    E --> F["Count bytes"]
    F --> G{"100 bytes<br/>or fewer?"}
    G -- No --> D
    G -- Yes --> H["Paste into<br/>App Store Connect"]
```

The keyword field is hidden text in App Store Connect that customers never see. On the App Store, search focuses on your app name, subtitle and this field. Google Play has no keyword field: there, your title and descriptions do this job, so this tutorial is Apple only.

## Step 1: List the words Apple already reads

Write down every word in your **app name** and **subtitle**, plus your **company name**. Apple's reference says your app is searchable by app name and company name, so you should not repeat them in the keyword list.

| Source | Example App's words |
|---|---|
| App name: `Example App: Budget Planner` | example, app, budget, planner |
| Subtitle: `Track spending and save money` | track, spending, and, save, money |
| Company name: `Example Studio` | example, studio |

**Done looks like:** a short "do not use" list. Every word on it is already working for you.

## Step 2: Remove everything that wastes space

Go through your shortlist and delete:

| Remove | Why | Example |
|---|---|---|
| Words in your name, subtitle or company name | Already searchable | budget, money |
| Names of categories and the word "app" | Apple's guidance lists them as words to avoid | finance, app |
| Plurals of words you already have in singular | Apple's guidance lists them as words to avoid | expenses (keep expense) |
| Duplicate words | Each word only needs to appear once | bill, bill |
| Other apps' or companies' names, trademarks | Not allowed | any competitor brand |
| Special characters like # or @ | Apple says they carry no extra weight in search | #budget |

**Done looks like:** every remaining word is new, relevant and allowed.

> [!WARNING]
> Apple does not allow competing app names, company names, unauthorized trademarks, celebrity names or irrelevant terms in the keyword field. A rejected update costs more than any keyword is worth.

## Step 3: Use single, singular words longer than two characters

Apple's reference says each keyword must be **greater than two characters**. Apple's guidance also tells you to avoid plurals of words you already include in singular form, so write the singular: `receipt`, not `receipts`.

Apple allows spaces inside a phrase (its own example is `Property,House,Real Estate`). Many ASO practitioners still split phrases into single words when each word is useful on its own, because a word that appears once can then serve several searches and the space between words costs a byte. Apple does not publish exactly how it combines words across fields, so treat this as a practice to measure (see [tutorial 05](05-measure-store-listing-changes.md)), not a rule.

**Done looks like:** a list of single words (plus any phrase whose words only make sense together), all singular, all three characters or longer.

## Step 4: Join with commas and no spaces

Separate keywords with a comma and **no space after it**. A space after each comma is a wasted byte, and in a 15-word field that is 14 bytes thrown away.

```text
Wrong:  expense, tracker, bill, reminder
Right:  expense,tracker,bill,reminder
```

**Done looks like:** one line of text, commas between words, no spaces except inside a deliberate phrase.

## Step 5: Count bytes, not characters

The limit is **100 bytes**, not 100 characters. For plain English letters it makes no difference: one letter is one byte. But many characters take more than one byte. In UTF-8, the standard way text is stored on the web and in most apps:

| Character type | Examples | Bytes per character |
|---|---|:---:|
| Basic Latin letters, digits, comma | a, Z, 7, `,` | 1 |
| Accented Latin letters | é, ü, ñ | 2 |
| Greek, Cyrillic, Hebrew, Arabic | α, б, ж | 2 |
| Chinese, Japanese, Korean | 家, 計, 簿 | 3 |

**Worked byte count:**

| Keyword text | Characters | Bytes | Math |
|---|:---:|:---:|---|
| `expense` | 7 | 7 | 7 x 1 |
| `dépense` (French) | 7 | 8 | 6 x 1 + 1 x 2 for é |
| `бюджет` (Russian) | 6 | 12 | 6 x 2 |
| `家計簿,家計管理,節約術` (Japanese) | 12 | 32 | 10 kanji x 3 + 2 commas x 1 |

So a Japanese keyword field holds at most 33 kanji (100 / 3 = 33.3), and fewer once you add commas. A Japanese field that "looks short" may already be full.

To check any text, run this in Python:

```python
text = "家計簿,家計管理,節約術"
print(len(text), "characters,", len(text.encode("utf-8")), "bytes")
# 12 characters, 32 bytes
```

> [!IMPORTANT]
> Character counters in most editors count characters, not bytes. For any language with accents or non-Latin script, count bytes with a tool like the snippet above, then confirm the final text is accepted in App Store Connect.

**Done looks like:** you know the byte count of your field, and it is 100 or fewer.

## Step 6: Fill the remaining bytes, then save it

If you have bytes left, go back to your shortlist and add the next relevant word that fits. Stop when no remaining word fits. Write the final field into the [listing planner](../templates/listing-planner.md) and log the change in the [listing change log](../templates/listing-change-log.csv), so you can measure it later.

The keyword field can be localized, so repeat Steps 1 to 6 for each language you support, with research done in that language.

**Done looks like:** a field between about 95 and 100 bytes, saved and logged.

## Worked example

Example Studio's current keyword field for Example App (name `Example App: Budget Planner`, subtitle `Track spending and save money`):

```text
budget planner, budget app, expense tracker, expenses, money, Example App, finance, bills
```

That is **89 bytes**. Here is what each entry is worth:

| Entry | Bytes | Verdict |
|---|:---:|---|
| `budget planner` | 14 | Remove: both words in the name |
| `budget app` | 10 | Remove: in the name, and "app" is on Apple's avoid list |
| `expense tracker` | 15 | Keep, as `expense,tracker` |
| `expenses` | 8 | Remove: plural of expense |
| `money` | 5 | Remove: in the subtitle |
| `Example App` | 11 | Remove: the app name |
| `finance` | 7 | Remove: a category name |
| `bills` | 5 | Keep, as singular `bill` |
| 7 commas + 7 spaces | 14 | Remove the 7 spaces |

The useful content, cleaned up, is `expense,tracker,bill`: **20 bytes**. So 89 - 20 = **69 bytes were wasted** on repeats, plurals, names and spaces.

**After**, filled from the shortlist:

```text
expense,tracker,bill,reminder,paycheck,household,goal,debt,income,receipt,family,cash,cost,split,tax
```

Byte check: the 15 words are 7 + 7 + 4 + 8 + 8 + 9 + 4 + 4 + 6 + 7 + 6 + 4 + 4 + 5 + 3 = 86 bytes, plus 14 commas = **100 bytes**.

| | Before | After |
|---|:---:|:---:|
| Bytes used | 89 | 100 |
| Useful new words | 3 | 15 |
| Wasted bytes | 69 | 0 |

## Try it yourself

Example Studio's white noise app is called `Example App: White Noise Sleep`, with the subtitle `Rain, fan and ocean sounds`. Its keyword field is:

```text
white noise, sleep sounds, rain, fans, baby, storms, Example App, relax
```

Find the wasted bytes, then write a cleaned version.

<details>
<summary><strong>Show the answer</strong></summary>

The original is 71 bytes. Problems:

- `white noise` (11): both words are in the name. Remove.
- `sleep sounds` (12): "sleep" is in the name and "sounds" in the subtitle. Remove.
- `rain` (4): in the subtitle. Remove.
- `fans` (4): plural, and "fan" is in the subtitle. Remove.
- `storms` (6): plural. Keep as `storm`.
- `Example App` (11): the app name. Remove.
- 7 spaces after commas (7). Remove.

Kept: `baby,storm,relax`, which is 4 + 5 + 5 + 2 commas = **16 bytes**. So 71 - 16 = 55 bytes were wasted. You now have 84 bytes to fill with new relevant words from your shortlist, such as `nap,thunder,lullaby,nature`.

</details>

## Common mistakes

- **Spaces after commas.** Each one wastes a byte. Fix: `word,word,word`.
- **Repeating the name or subtitle.** Apple already reads those words. Fix: remove every word from Step 1's list.
- **Plurals next to singulars.** Apple advises against it. Fix: keep the singular only.
- **Counting characters in non-Latin languages.** A Japanese or Russian field can be over the limit while it looks short. Fix: count bytes.
- **Adding competitor names.** Not allowed and risks rejection. Fix: use descriptive words only.

## Checklist

- [ ] No words from my app name, subtitle or company name
- [ ] No category names, no "app", no competitor or company names
- [ ] Singular words only, each longer than two characters
- [ ] Commas between keywords, no spaces after them
- [ ] I counted bytes, not characters, for every localization
- [ ] The field uses close to all 100 bytes
- [ ] I logged the change so I can measure it

## Official sources

- Apple: [Platform version information](https://developer.apple.com/help/app-store-connect/reference/app-information/platform-version-information/)
- Apple: [Creating your product page](https://developer.apple.com/app-store/product-page/)
- Apple: [App information reference](https://developer.apple.com/help/app-store-connect/reference/app-information/app-information/)
- Apple: [App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/)

---

[← Previous: How to do keyword research for your app](02-keyword-research-for-apps.md) · [All tutorials](README.md) · [Next: How to plan app store screenshots that convert →](04-screenshots-that-convert.md)

<sub>Want this done automatically? ASO Sensor tracks your keyword ranks on the App Store and Google Play, flags your competitors' listing changes as they ship, and links each update you make to what happened next in rankings. [Start free](https://asosensor.com/?utm_source=github&utm_medium=docs&utm_campaign=aso-sensor-tutorials).</sub>
