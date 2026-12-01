# Day 16 – Exploratory Data Analysis (EDA) on Sample News Datasets

| Field | Details |
| --- | --- |
| **Date** | 13 July 2026 (Monday) |
| **Training Week** | Week 4 |
| **Phase** | Learning Phase – Pandas |
| **Organization** | Sortiq Solutions Pvt. Ltd. |

## Objectives
- Conduct end-to-end EDA on a news classification dataset using Pandas.
- Check class balance, text length distributions, outliers, and common tokens.
- Prepare a clean, analysis-ready CSV dataset.

## Topics Covered
- Systematic EDA checklist: shape, nulls, duplicates, label balance, outlier lengths
- Detecting boilerplate prefixes (e.g., publisher tags) that could leak labels to a classifier
- Computing top n-grams / word frequencies using `collections.Counter` with Pandas
- Saving curated datasets for downstream visualization and modeling

## Practical Work & Implementation
- Audited a sample dataset for extremely short (<10 words) or empty articles and filtered noisy rows.
- Computed class ratios and verified near-50/50 balance between Real and Fake articles.
- Inspected the top 20 frequent words per class to spot clickbait or sensational patterns.

```python
from collections import Counter

fake_words = " ".join(combined.loc[combined["label"] == "FAKE", "text"]).lower().split()
print("Top 10 tokens in FAKE:", Counter(fake_words).most_common(10))
```

## Key Takeaways
- EDA catches hidden shortcuts (like source tags or duplicate articles) before model training begins.
- Understanding class balance helps select appropriate evaluation metrics.

---
[← Day 15](Day%2015.md) | [Index (readme.md)](readme.md) | [Day 17 →](Day%2017.md)