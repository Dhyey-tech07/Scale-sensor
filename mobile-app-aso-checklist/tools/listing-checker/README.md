# `listing-checker`

> [!NOTE]
> **In development.** This tool is being built in the open. Watch or star the repository to see it land.

## What it will do

- Check every field against its character limit (and the keyword field against 100 bytes)
- Check keyword field format: commas, spaces, repeated words, words already in the name or subtitle
- Flag words that stores do not allow in titles, such as ranking and price claims
- Flag mentions of the other platform in your listing

## Planned usage

```bash
python tools/listing-checker/listing_checker.py sample-data/listing-sample.json
```

## Privacy

The tool will only read a local file. It will make no network calls and send nothing anywhere.

## Requirements

Python 3.9 or newer. No packages to install.

[← Back to the guide](../../README.md)
