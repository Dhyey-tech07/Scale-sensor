# `notification-receiver`

> [!NOTE]
> **In development.** This tool is being built in the open. Watch or star the repository to see it land.

## What it will do

- Verify Apple's signed notifications with Apple's official App Store Server Library
- Save the raw notification first, then process it
- Ignore duplicates using the notification's unique ID
- Reply quickly so the store does not retry needlessly
- Log refunds to a simple file you can open in a spreadsheet

## Planned usage

```bash
cd examples/notification-receiver
npm install
npm start
```

## Privacy

This is a learning project, not a product. It will never store real customer data in this repository, and its sample notifications are invented.

## Requirements

Node.js (current LTS). Packages are installed with `npm install`.

[← Back to the guide](../../README.md)
