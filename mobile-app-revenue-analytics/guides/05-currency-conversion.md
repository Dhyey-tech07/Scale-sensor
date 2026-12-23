# 05. Currency conversion done right

> [!NOTE]
> **Draft outline.** The full step-by-step tutorial is being written. This page shows exactly what it will cover.

**Time to read:** 6 min · **Level:** Intermediate · **Last reviewed:** December 2026

## You will learn

- Why each day must be converted at that day's rate
- Why you convert each row first and add up second
- How store payouts use their own exchange rates
- How to keep past months stable

## Before you start

- A source of daily exchange rates you trust
- One month of store report rows with currency columns

## Steps this guide will walk through

1. List every currency in your report
2. Pick one reporting currency for the whole team
3. Store one exchange rate per currency per day
4. Convert each row at the rate for its own date
5. Add the converted rows together
6. Lock past months so they do not change when rates move

## Worked example

Invented sales in EUR, JPY and GBP over three days are converted twice: once correctly per day, and once at today's rate, to show how the second method changes last month's total.

## Common mistakes

- Converting a monthly total at today's rate
- Adding yen and dollars before converting
- Expecting your converted total to equal the bank deposit to the cent

## Official sources

- Apple: [Financial report fields](https://developer.apple.com/help/app-store-connect/reference/reporting/financial-report-fields/)
- Google: [Download and export monthly reports](https://support.google.com/googleplay/android-developer/answer/6135870)

---

[← Previous: Store commission explained](04-store-commission.md) · [All guides](README.md) · [Next: Time zones and report delays →](06-time-zones-and-delays.md)
