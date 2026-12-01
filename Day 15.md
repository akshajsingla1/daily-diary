# Day 15 – Data Transformation, GroupBy Aggregations & Merging

| Field | Details |
| --- | --- |
| **Date** | 10 July 2026 (Friday) |
| **Training Week** | Week 3 |
| **Phase** | Learning Phase – Pandas |
| **Organization** | Sortiq Solutions Pvt. Ltd. |

## Objectives
- Group and aggregate tabular data using `.groupby()` and `.agg()`.
- Apply custom transformation functions with `.apply()`.
- Combine multiple datasets using `pd.concat()` and `pd.merge()`.

## Topics Covered
- `groupby()` split-apply-combine workflow with `.agg(['count', 'mean', 'median'])`
- Combining separate real and fake news CSV files using `pd.concat(..., ignore_index=True)`
- Relational joins with `pd.merge()` (`inner`, `left`, `outer`)
- Shuffling combined datasets using `df.sample(frac=1, random_state=42)`

## Practical Work & Implementation
- Loaded separate `real_news.csv` and `fake_news.csv` files, assigned target labels, merged them via `pd.concat()`, and shuffled rows.
- Grouped articles by label to compare average headline length, body word count, and quote counts.
- Applied a custom Python cleaning function across a DataFrame column using `.apply()`.

```python
combined = pd.concat([real_df.assign(label="REAL"), fake_df.assign(label="FAKE")], ignore_index=True)
combined = combined.sample(frac=1, random_state=42).reset_index(drop=True)
summary = combined.groupby("label")["word_count"].agg(["count", "mean", "median"])
```

## Key Takeaways
- Merging and shuffling separate class files ensures balanced batching before train/test splitting.
- `groupby().agg()` quickly reveals structural differences between Real and Fake news samples.

---
[← Day 14](Day%2014.md) | [Index (readme.md)](readme.md) | [Day 16 →](Day%2016.md)