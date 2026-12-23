# `review-sorter`

> [!NOTE]
> **In development.** This tool is being built in the open. Watch or star the repository to see it land.

## What it will do

- Read reviews from a CSV file (date, stars, text, app version)
- Sort them using keyword rules in a simple file you can edit ([category-rules.txt](../../templates/category-rules.txt))
- Show counts, share and average stars per category
- List the top reviews in each category so you can read them

## Planned usage

```bash
python tools/review-sorter/review_sorter.py sample-data/reviews-sample.csv
```

## Privacy

The tool will only read local files. It will make no network calls and send nothing anywhere.

## Requirements

Python 3.9 or newer. No packages to install.

[← Back to the guide](../../README.md)
