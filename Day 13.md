# Day 13 – Pandas Indexing, Selection, Filtering & Sorting

| Field | Details |
| --- | --- |
| **Date** | 08 July 2026 (Wednesday) |
| **Training Week** | Week 3 |
| **Phase** | Learning Phase – Pandas |
| **Organization** | Sortiq Solutions Pvt. Ltd. |

## Objectives
- Select columns and rows accurately using `.loc[]` (label-based) and `.iloc[]` (position-based).
- Filter rows with compound boolean conditions and `.isin()` / `.str.contains()`.
- Sort DataFrames by single or multiple columns.

## Topics Covered
- Column selection (`df['col']`, `df[['col1', 'col2']]`)
- Row/column slicing with `.loc[]` and `.iloc[]`
- Boolean filtering with `&`, `|`, `~`, `.isin()`, and `.between()`
- Sorting via `.sort_values()` and resetting indices with `.reset_index(drop=True)`

## Practical Work & Implementation
- Filtered news articles by label (`REAL` vs `FAKE`), minimum word count, and specific topic categories.
- Extracted the top 10 longest and shortest articles using `.sort_values()`.
- Practiced `.loc` assignments without triggering `SettingWithCopyWarning`.

```python
filtered = df.loc[(df["label"] == "FAKE") & (df["word_count"] > 50), ["title", "label"]]
top_articles = df.sort_values(by="word_count", ascending=False).head(10)
```

## Key Takeaways
- Using `.loc[condition, columns]` cleanly avoids chained-indexing warnings.
- Resetting indices after filtering prevents alignment bugs in downstream steps.

---
[← Day 12](Day%2012.md) | [Index (readme.md)](readme.md) | [Day 14 →](Day%2014.md)