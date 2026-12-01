# Day 18 – Bar Charts, Histograms & Pie Charts for Data Distributions

| Field | Details |
| --- | --- |
| **Date** | 15 July 2026 (Wednesday) |
| **Training Week** | Week 4 |
| **Phase** | Learning Phase – Matplotlib |
| **Organization** | Sortiq Solutions Pvt. Ltd. |

## Objectives
- Visualize categorical counts with vertical and horizontal bar charts.
- Analyze continuous distributions using histograms.
- Compare proportional shares using pie/donut charts.

## Topics Covered
- Vertical (`ax.bar`) and horizontal (`ax.barh`) bar charts with value annotations
- Grouped/stacked bar charts for comparing multiple series
- Histograms (`ax.hist`, choosing `bins`) for length and score distributions
- Pie charts (`ax.pie`, `autopct`, `startangle`) for class proportions

## Practical Work & Implementation
- Built a class distribution bar chart and pie chart showing Real vs Fake article counts.
- Plotted overlapping histograms comparing article word counts and readability scores across categories.
- Created horizontal bar charts for top-weighted positive and negative keywords.

```python
fig, ax = plt.subplots()
ax.bar(["REAL", "FAKE"], [real_total, fake_total], color=["#34d399", "#f87171"])
ax.set_title("Dataset Class Distribution")
ax.set_ylabel("Article Count")
```

## Key Takeaways
- Horizontal bar charts (`barh`) are ideal when labels are long words or feature names.
- Histograms quickly reveal skewness and outliers in text lengths and credibility scores.

---
[← Day 17](Day%2017.md) | [Index (readme.md)](readme.md) | [Day 19 →](Day%2019.md)