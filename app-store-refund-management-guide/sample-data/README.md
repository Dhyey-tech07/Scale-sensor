# Sample data

Practice files for the guides. **Everything here is invented.** There is no real customer, transaction, key or app in these files.

| File | Shows | Used in |
|---|---|---|
| [apple-refund-notification.json](apple-refund-notification.json) | The decoded content of an Apple `REFUND` notification | [Guide 02](../guides/02-apple-refund-process.md) |
| [apple-consumption-request.json](apple-consumption-request.json) | The decoded content of an Apple `CONSUMPTION_REQUEST` notification | [Guide 03](../guides/03-consumption-requests.md) |
| [google-voided-purchases.json](google-voided-purchases.json) | A Voided Purchases API response with one voided order | [Guide 04](../guides/04-google-play-refunds-and-chargebacks.md) |

> [!IMPORTANT]
> Real Apple notifications arrive **signed**. These files show the decoded content only, so you can see the fields. Always verify a real notification before you trust it. [Guide 05](../guides/05-receiving-notifications.md) shows how.

Field names follow Apple's and Google's public documentation. Check the official pages linked in each guide for the current list of fields and values.

[← Back to the guide](../README.md)
