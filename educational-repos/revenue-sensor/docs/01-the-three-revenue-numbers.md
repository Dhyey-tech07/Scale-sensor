# The three revenue numbers: customer paid, after tax, payout

**By the end you will be able to describe any store sale three ways, find each number in Apple and Google reports, and write down the one basis your whole team will use.**

**Time:** 12 min · **Level:** Beginner · **You need:** access to App Store Connect or Google Play Console reports (or the invented examples below) · **Last reviewed:** December 2026

## What you will learn

- What "customer paid", "revenue after tax" and "payout" mean, in one sentence each
- Which column in Apple and Google reports shows which number
- How refunds change all three numbers
- How to pick one basis for your team and write it down so nobody mixes them again

```mermaid
flowchart LR
    A["Customer paid<br/>(price incl. tax)"] -->|"minus tax"| B["Revenue after tax"]
    B -->|"minus store commission"| C["Payout<br/>(your money)"]
    C -->|"minus bank fees,<br/>withholding, FX"| D["Bank deposit"]
```

## Step 1: Learn the three definitions

Every sale in an app store can be described by three numbers. They are all correct. They just stop at different points on the way from the customer's card to your account.

| Number | Also called | What it is |
|---|---|---|
| **Customer paid** | Gross, customer price | What the buyer was charged, including sales tax or VAT where the store collects it |
| **Revenue after tax** | Net of tax | Customer paid minus the tax the store collects and pays to the government for you |
| **Payout** | Proceeds, earnings | Revenue after tax minus the store commission. This is the money that belongs to you |

The order never changes: tax comes off first, then commission. Commission is charged on the after-tax amount, not on what the customer paid.

**Done when:** you can say, without looking, which of the three numbers pays your salaries. (Payout.)

## Step 2: Find the three numbers in Apple reports

Apple's Summary Sales report (in Sales and Trends) has one row per product, country and day. Three columns matter here:

| Apple column | Which number | Note |
|---|---|---|
| `Units` | Count | Negative units mean refunds |
| `Customer Price` | Customer paid, **per unit** | Includes the taxes Apple collects and remits |
| `Developer Proceeds` | Payout, **per unit** | Customer price minus applicable taxes and Apple's commission |

Revenue after tax is not a column. You calculate it:

```text
Customer paid (row)      = Units x Customer Price
Payout (row)             = Units x Developer Proceeds
Revenue after tax (unit) = Developer Proceeds / (1 - commission rate)
```

Apple's standard commission is 30%. It is 15% for members of the App Store Small Business Program (developers with up to $1M in proceeds in the previous calendar year) and for auto-renewable subscriptions after one year of paid service.

> [!NOTE]
> On an Apple refund row, `Units` and `Customer Price` are negative, while `Developer Proceeds` stays a positive per-unit amount. Multiply `Units x Developer Proceeds` and the row total comes out negative, which is what you want.

**Done when:** you can point to one sale row and one refund row and compute customer paid and payout for each.

## Step 3: Find the three numbers in Google Play reports

Google Play splits the numbers across two reports.

| Google report and column | Which number |
|---|---|
| Estimated sales report, `Charged Amount` | Customer paid (item price plus taxes collected, in the buyer's currency) |
| Estimated sales report, `Item Price` | Revenue after tax (price before tax, in the buyer's currency) |
| Earnings report, sum of `Amount (Merchant Currency)` | Payout (charges minus Google fees, refunds and other lines, in your payout currency) |

The estimated sales report does not deduct Google's fees, so it cannot show payout. The earnings report has one row per transaction line (a charge, a Google fee, a refund and so on), already converted to the currency you are paid in. [Tutorial 03](03-understand-google-play-console-data.md) walks through it row by row.

> [!WARNING]
> Google Play changed its service fee structure in 2026. Do not copy a fee percentage from a blog post. Check your current rate on Google's fee pages and in the `Service Fee %` column of your own earnings report.

**Done when:** you know which Google report to open for each of the three numbers.

## Step 4: See how refunds move all three numbers

A refund reverses a sale at every level. If a customer paid 12.00 and got it back, customer paid drops by 12.00, revenue after tax drops by the after-tax amount, and payout drops by the payout amount.

What matters is that you subtract the refund **on the same basis** as the sale. A common error is to subtract a refund at customer price from revenue counted at payout. That makes refunds look bigger than they were.

**Done when:** every refund in your sheet is stored in the same basis as your revenue.

## Step 5: Pick one basis for your team

Pick one of the three and call it "revenue" everywhere: dashboards, ad reports, board updates, monthly P&L.

| Basis | Good for | Weakness |
|---|---|---|
| Customer paid | Comparing prices, matching what users see | Includes money that was never yours (tax, commission) |
| Revenue after tax | Comparing countries with different tax rates | Still includes the store's commission |
| Payout | Profit, ad spend decisions, cash planning | Changes if your commission rate changes |

Most teams use **payout**, because that is what pays the bills, and because profit only makes sense when revenue and costs are both money you actually have.

> [!IMPORTANT]
> The wrong basis is less harmful than two bases. A team that uses customer paid everywhere can still make good decisions. A team where marketing uses customer paid and finance uses payout will argue every week about numbers that are both correct.

**Done when:** the team has agreed on one basis, out loud, in a meeting or a written thread.

## Step 6: Write it down and label every report

Open the [metric definitions template](../templates/metric-definitions.md) and fill in the "Revenue" row: the basis, the currency, the time zone and whether refunds are subtracted. Then add a small label to every chart and sheet, for example "Revenue = payout, USD, refunds subtracted".

**Done when:** a new team member could read any of your reports and know which of the three numbers they are looking at.

## Worked example

Example Studio sells Example App on the App Store. It is in the Small Business Program (15% commission). In one week it sold an annual and a monthly subscription in a country with a 20% tax rate (rate invented for easy math). Three annual subscriptions were refunded.

| Row | Units | Customer price (per unit) | After tax (per unit) | Payout (per unit) |
|---|---:|---:|---:|---:|
| Annual subscription | 50 | 60.00 | 50.00 | 42.50 |
| Monthly subscription | 400 | 6.00 | 5.00 | 4.25 |
| Annual refund | -3 | 60.00 | 50.00 | 42.50 |

The per-unit math: 60.00 / 1.20 = 50.00 after tax. 50.00 x (1 - 0.15) = 42.50 payout. Same for the monthly: 6.00 / 1.20 = 5.00, and 5.00 x 0.85 = 4.25.

| Number | Math | Total |
|---|---|---:|
| Customer paid | 50 x 60.00 + 400 x 6.00 - 3 x 60.00 = 3,000 + 2,400 - 180 | **5,220.00** |
| Revenue after tax | 47 x 50.00 + 400 x 5.00 = 2,350 + 2,000 | **4,350.00** |
| Payout | 47 x 42.50 + 400 x 4.25 = 1,997.50 + 1,700 | **3,697.50** |

Check: 5,220.00 / 1.20 = 4,350.00, and 4,350.00 x 0.85 = 3,697.50. One week, three correct answers. If Example Studio's team uses payout, its revenue for the week is 3,697.50.

## Try it yourself

An app sells a one-time unlock. Customer price is 24.00 including a 20% tax (invented). The developer pays the standard 30% commission. In one week, 10 units sold and 1 was refunded. Calculate all three numbers for the week.

<details>
<summary><strong>Show the answer</strong></summary>

Per unit: after tax = 24.00 / 1.20 = 20.00. Payout = 20.00 x (1 - 0.30) = 14.00.

Net units = 10 - 1 = 9.

- Customer paid: 9 x 24.00 = **216.00**
- Revenue after tax: 9 x 20.00 = **180.00**
- Payout: 9 x 14.00 = **126.00**

If you got 240.00 for customer paid, you forgot the refund.

</details>

## Common mistakes

- **Calling different numbers "revenue" in different places.** Fix: one basis, written in your metric definitions, on every label.
- **Taking commission off the customer price.** Fix: remove tax first, then apply commission to the after-tax amount.
- **Reading `Developer Proceeds` as a row total.** Fix: it is per unit. Multiply by `Units`.
- **Treating Google's estimated `Charged Amount` as payout.** Fix: payout comes from the earnings report, which includes Google's fees.
- **Subtracting refunds on a different basis.** Fix: store refunds in the same basis as revenue.

## Checklist

- [ ] I can define customer paid, revenue after tax and payout in one sentence each
- [ ] I know which Apple columns show customer price and proceeds, and that both are per unit
- [ ] I know which Google report shows payout
- [ ] My team has agreed on one revenue basis
- [ ] The basis is written in our metric definitions file
- [ ] Every chart and sheet says which basis it uses

## Official sources

- Apple: [Summary Sales Report fields](https://developer.apple.com/help/app-store-connect/reference/reporting/summary-sales-report/)
- Apple: [Financial report fields](https://developer.apple.com/help/app-store-connect/reference/reporting/financial-report-fields/)
- Apple: [App Store Small Business Program](https://developer.apple.com/app-store/small-business-program/)
- Google: [Download and export monthly reports](https://support.google.com/googleplay/android-developer/answer/6135870)
- Google: [Service fees](https://support.google.com/googleplay/android-developer/answer/112622)
- Google: [Understanding Google Play's lower service fees](https://support.google.com/googleplay/android-developer/answer/16954621)

---

[All tutorials](README.md) · [Next: How to track mobile app revenue across both stores →](02-track-mobile-app-revenue.md)

<sub>Want this done automatically? Revenue Sensor connects App Store Connect, Google Play and your ad networks and shows real profit for every app, one net figure after commission, tax and refunds, per app, country and day. [Start free](https://revenuesensor.com/?utm_source=github&utm_medium=docs&utm_campaign=revenue-sensor-tutorials), no credit card required.</sub>
