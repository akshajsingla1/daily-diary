# Day 14 – Data Cleaning – Missing Values, Duplicates & String Operations

| Field | Details |
| --- | --- |
| **Date** | 09 July 2026 (Thursday) |
| **Training Week** | Week 3 |
| **Phase** | Learning Phase – Pandas |
| **Organization** | Sortiq Solutions Pvt. Ltd. |

## Objectives
- Detect and handle `NaN` / null values using `.isna()`, `.dropna()`, and `.fillna()`.
- Identify and remove duplicate articles that can bias ML evaluation.
- Apply vectorized `.str` methods across text columns.

## Topics Covered
- Detecting nulls (`df.isna().sum()`) and choosing between dropping or imputing (`fillna('')`)
- Detecting and dropping duplicate rows (`.duplicated()`, `.drop_duplicates(subset=['text'])`)
- Type conversions (`.astype()`) and datetime parsing (`pd.to_datetime()`)
- Vectorized text operations via `.str.lower()`, `.str.strip()`, `.str.len()`, `.str.replace()`

## Practical Work & Implementation
- Cleaned a messy sample news dataset by filling empty titles, dropping rows with missing article text, and removing duplicate entries.
- Added derived columns such as `char_count` and `word_count` using `.str.len()` and `.str.split().str.len()`.
- Combined `title` and `text` columns cleanly into a single `combined_text` feature column.

```python
df["title"] = df["title"].fillna("")
df = df.dropna(subset=["text"]).drop_duplicates(subset=["text"]).reset_index(drop=True)
df["word_count"] = df["text"].str.split().str.len()
```

## Key Takeaways
- Duplicate news articles across train and test splits cause data leakage and inflated accuracy.
- Vectorized `.str` accessors clean thousands of rows concisely.

---
[← Day 13](Day%2013.md) | [Index (readme.md)](readme.md) | [Day 15 →](Day%2015.md)