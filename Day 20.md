# Day 20 – Data Visualization Mini-Project – News Dataset Insights

| Field | Details |
| --- | --- |
| **Date** | 17 July 2026 (Friday) |
| **Training Week** | Week 4 |
| **Phase** | Learning Phase – Matplotlib |
| **Organization** | Sortiq Solutions Pvt. Ltd. |

## Objectives
- Combine Pandas EDA and Matplotlib plotting into a complete exploratory notebook/script.
- Generate visual evidence of linguistic differences between real and fake news.
- Prepare reusable visualization helpers for model evaluation.

## Topics Covered
- Integrating Pandas `.plot()` with Matplotlib customization
- Visualizing top TF-IDF / word frequency differences between classes
- Comparing readability, quote frequency, and sensational keyword counts visually

## Practical Work & Implementation
- Produced a set of exploratory plots on the sample news dataset: class balance, word-length histogram, top tokens bar chart, and sentiment breakdown.
- Saved all figures to an output folder and reviewed insights to guide feature design.

```python
counts = df["label"].value_counts()
ax = counts.plot(kind="bar", color=["#34d399", "#f87171"], title="News Samples by Class")
ax.set_ylabel("Articles")
```

## Key Takeaways
- Visualizing the dataset confirms hypotheses (e.g., sensational articles use shorter sentences or fewer direct quotes) before modeling.
- Pandas + Matplotlib together form a rapid EDA feedback loop.

---
[← Day 19](Day%2019.md) | [Index (readme.md)](readme.md) | [Day 21 →](Day%2021.md)