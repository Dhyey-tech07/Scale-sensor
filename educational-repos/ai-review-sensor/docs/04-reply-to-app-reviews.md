# How to reply to app reviews (with examples)

**By the end you will have a four-part reply structure, ready-to-edit examples for the most common review types, and a clear rule for what never to write.**

**Time:** 20 min · **Level:** Beginner · **You need:** a reply role in App Store Connect or the reply permission in Play Console · **Last reviewed:** December 2026

## What you will learn

- Who can reply on each store and how replies behave once posted
- A four-part structure that works for almost every review
- What never to write in a public reply
- Example replies for bug, billing, feature request and praise reviews
- How to follow up after a fix, and why you report spam instead of replying

```mermaid
flowchart LR
    A["New<br/>review"] --> B{"Spam or<br/>abuse?"}
    B -- Yes --> C["Report it,<br/>do not reply"]
    B -- No --> D["Write reply<br/>4 parts"]
    D --> E["Ship fix"]
    E --> F["Edit reply<br/>with update"]
```

## Step 1: Check who can reply and how replies work

Replies are public. Everyone reading your store page sees them, not only the reviewer.

| | App Store | Google Play |
|---|---|---|
| Who can reply | Account Holder, Admin or Customer Support role | Users with the "Reply to reviews" permission |
| Replies per review | One response, which you can edit or delete | One reply, which you can edit |
| After you reply | The reviewer is notified and can update their review | The user gets a notification and can update their review |
| Length | Check Apple's current limit in App Store Connect | 350 characters through the API |
| Where | App Store Connect, **Ratings and Reviews**, or the App Store Connect API | Play Console, **Ratings and reviews**, or the Google Play Developer API |

On the App Store, a new response can take up to 24 hours to appear and shows as pending until then. On Google Play, replies should be plain text.

Keeping every reply to 350 characters or fewer gives you one version that fits both stores.

**Done when:** the people who will reply have the right role or permission on both stores.

## Step 2: Decide which reviews to answer first

If you cannot answer everything, Apple suggests starting with the lowest ratings and reviews about technical issues in the current version. Using your tags from [tutorial 02](02-analyze-app-store-customer-reviews.md), sort Negative first, then Crash or bug and Billing.

**Done when:** you have a short reply queue for today, worst problems at the top.

## Step 3: Use the four-part structure

Every good reply has the same four parts. Keep each part to one sentence.

| Part | What it does | Example |
|---|---|---|
| 1. Thank and name the problem | Shows you read this review, not a template | "Thanks for telling us export crashes on PDF." |
| 2. Explain or own it | Says what is going on, without excuses | "This is a bug in 5.1.0 and our team is on it." |
| 3. Give a next step | Something the user can do or expect | "A fix is in testing. Updating when it is live will solve it." |
| 4. Offer a private channel | Moves details out of public view | "If it keeps happening, our in-app Help page reaches us directly." |

Write in the reviewer's language. Apple recommends personalized responses rather than generic ones for similar reviews.

**Done when:** your draft has all four parts and mentions the specific problem the reviewer described.

## Step 4: Check what never to write

> [!WARNING]
> Never ask for an email address, phone number, order number or any personal detail in a public reply. Point the user to your support page or in-app help instead. Apple's guidance asks you to keep responses respectful and free of personal information, marketing language and spam.

Also never:

- Argue, blame the user or get defensive
- Promise a feature or a date you are not sure about
- Paste the same reply under many reviews
- Turn the reply into an ad or a promotion

**Done when:** the draft passes every line above.

## Step 5: Adapt the examples

All examples below are invented and under 350 characters. More are in the [reply examples template](../templates/reply-examples.md).

**Bug report.** Review: "Crashes every time I export a PDF. 1 star."

> Thanks for telling us about the PDF export crash, and sorry it got in your way. It is a bug in version 5.1.0 and the fix is in testing now. Once the update is live, exporting should work again. If it still crashes after updating, tap Help in the app and we will look into it with you.

**Billing problem.** Review: "Charged twice for my subscription this month."

> Sorry about the double charge, we know how frustrating that is. Payments for this app are handled by the store, so the fastest route is the store's purchase help page, where you can report the charge. If you also contact us through Help in the app, we will check your subscription status on our side.

Adapt the second sentence per store: Apple asks developers to direct billing and download problems to Apple Support, while on Google Play you can refund directly from Play Console.

**Feature request.** Review: "Great app but please add dark mode."

> Thank you for the kind words and for asking about dark mode. You are not the only one, and we have shared your request with the team that plans our updates. We cannot promise a date yet, but we read every request like yours.

**Praise.** Review: "Love the new widgets!"

> That is great to hear, thank you! The widgets took the team a while to get right, so your review made our day. If you have ideas for more widgets, tap Help in the app and send them our way.

**Done when:** each reply you post sounds like it was written for that one reviewer.

## Step 6: Follow up after the fix

When the fix ships, edit your original reply (you only get one per review) and name the version that fixes it.

> [!TIP]
> On Google Play, the API documentation says the user is notified only the first time you reply to a created or modified review. An edited reply may not send a new notification, so make the update clear on its own for anyone reading the page.

Follow-up example:

> Update: the PDF export crash is fixed in version 5.1.1, now available. Thanks again for reporting it and for your patience. If anything still looks wrong after updating, tap Help in the app and we will sort it out.

**Done when:** every reviewer who reported the fixed bug has an updated reply.

## Step 7: Report spam and abuse, do not reply

A reply only draws attention to spam or abuse. Report it instead.

- **App Store:** use **Report a Concern** under the review in App Store Connect. The reviewer is not notified that you reported it.
- **Google Play:** use Google's process for reporting inappropriate reviews, linked from the Play Console help on ratings and reviews.

**Done when:** spam is reported, not answered, and noted in your sheet so it does not count toward your themes.

## Worked example

Example Studio gets 40 new reviews in one week (invented numbers). One person replies, at about 3 minutes per reply.

| Group | Reviews | Reply? | Minutes |
|---|---|---|---|
| Negative, Crash or bug or Billing | 12 | Yes, all | 12 × 3 = 36 |
| Negative, other categories | 8 | Yes, all | 8 × 3 = 24 |
| Mixed (requests, high-star bugs) | 7 | Yes, all | 7 × 3 = 21 |
| Positive | 11 | A few, 4 of them | 4 × 3 = 12 |
| Spam | 2 | No, reported | 0 |
| **Total** | **40** | **31 replies** | **93** |

Check: 12 + 8 + 7 + 11 + 2 = 40 reviews, 12 + 8 + 7 + 4 = 31 replies, and 36 + 24 + 21 + 12 = 93 minutes a week. All 27 negative and mixed reviews get a reply.

## Try it yourself

Rewrite this invented reply so it follows the four-part structure and breaks none of the rules in Step 4.

> We're sorry you feel that way but the app works fine for everyone else. Please send your email and order number here so we can check. Also try our new Pro plan, 50% off this week!

The review was: "App freezes on the login screen since the update. 1 star."

<details>
<summary><strong>Show the answer</strong></summary>

What was wrong: it blames the user ("works fine for everyone else"), asks for personal details in public, and adds a promotion.

One good rewrite:

> Thanks for letting us know the app freezes on the login screen since the update, and sorry for the trouble. We are looking into it now and will update this reply when a fix is live. If it keeps freezing, tap Help in the app so we can look into it with you privately.

It names the problem, owns it, gives a next step and moves details to a private channel, in under 350 characters.

</details>

## Common mistakes

- **Copy and paste replies.** Fix: name the specific problem in sentence one.
- **Asking for details in public.** Fix: point to in-app help or your support page.
- **Promising dates.** Fix: say "in testing" or "on our list" only when true.
- **Never coming back after the fix.** Fix: edit the reply when the fix ships.
- **Replying to spam.** Fix: report it through the store.

## Checklist

- [ ] Everyone who replies has the right role or permission on both stores
- [ ] I answer negative, bug and billing reviews first
- [ ] Every reply follows the four parts and is 350 characters or fewer
- [ ] No reply asks for personal details or promotes anything
- [ ] I edit my reply after a fix ships
- [ ] Spam and abuse are reported, not answered

## Official sources

- Apple: [Respond to reviews](https://developer.apple.com/help/app-store-connect/monitor-ratings-and-reviews/respond-to-reviews/)
- Apple: [Ratings, reviews, and responses](https://developer.apple.com/app-store/ratings-and-reviews/)
- Apple: [App Review Guidelines (section 5.6.1)](https://developer.apple.com/app-store/review/guidelines/)
- Google: [Reply to Reviews](https://developers.google.com/android-publisher/reply-to-reviews)
- Google: [reviews.reply reference](https://developers.google.com/android-publisher/api-ref/rest/v3/reviews/reply)
- Google: [View and analyze your app's ratings and reviews](https://support.google.com/googleplay/android-developer/answer/138230)

---

[← Previous: How to find bugs in your reviews before they hurt your rating](03-find-bugs-in-reviews.md) · [All tutorials](README.md) · [Next: How to run a weekly review report your team will read →](05-weekly-review-report.md)

<sub>Want this done automatically? AI Review Sensor brings your App Store, Google Play and Google Business Profile reviews into one inbox, sorts them by sentiment, topic and intent, and drafts replies in your brand voice that nothing posts until you approve. [Start free](https://aireviewsensor.com/?utm_source=github&utm_medium=docs&utm_campaign=ai-review-sensor-tutorials), no credit card required.</sub>
