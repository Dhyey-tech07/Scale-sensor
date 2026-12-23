# `revenue-cli`

> [!NOTE]
> **In development.** This tool is being built in the open. Watch or star the repository to see it land.

## What it will do

- Read Apple Summary Sales reports and Google Play earnings reports (CSV or TSV)
- Separate purchases, renewals and refunds
- Convert each row to your currency at a rate you supply, per day
- Print a summary or write a clean CSV for your spreadsheet

## Planned usage

```bash
python tools/revenue-cli/revenue_cli.py sample-data/apple-sales-sample.txt
```

## Privacy

The tool will only read local files. It will make no network calls and send nothing anywhere. The source will be short on purpose, so you can read all of it.

## Requirements

Python 3.9 or newer. No packages to install.

[← Back to the guide](../../README.md)
