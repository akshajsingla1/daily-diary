# Day 12 – Introduction to Pandas – Series, DataFrames & Data Loading

| Field | Details |
| --- | --- |
| **Date** | 07 July 2026 (Tuesday) |
| **Training Week** | Week 3 |
| **Phase** | Learning Phase – Pandas |
| **Organization** | Sortiq Solutions Pvt. Ltd. |

## Objectives
- Understand Pandas `Series` and `DataFrame` structures for tabular data.
- Load datasets from CSV and JSON files into DataFrames.
- Inspect dataset structure, summary statistics, and column types.

## Topics Covered
- Creating `pd.Series` and `pd.DataFrame` from dictionaries and lists
- Reading/writing files with `pd.read_csv()`, `pd.read_json()`, and `.to_csv(index=False)`
- Inspecting data: `.head()`, `.tail()`, `.shape`, `.columns`, `.info()`, `.describe()`, `.value_counts()`

## Practical Work & Implementation
- Loaded sample CSV news datasets (`Fake.csv` / `True.csv` style schemas with `title`, `text`, `subject`, `label`).
- Checked row counts, column types, and class distribution using `.value_counts()`.
- Exported a small subset of cleaned records back to CSV.

```python
import pandas as pd

df = pd.read_csv("sample_news.csv")
print(df.shape)
print(df["label"].value_counts())
```

## Key Takeaways
- Pandas DataFrames provide an intuitive tabular interface for inspecting labeled ML datasets.
- Always inspect `.shape`, `.info()`, and `.value_counts()` first to spot class imbalance or missing fields.

---
[← Day 11](Day%2011.md) | [Index (readme.md)](readme.md) | [Day 13 →](Day%2013.md)