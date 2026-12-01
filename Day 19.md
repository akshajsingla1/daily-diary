# Day 19 – Scatter Plots, Multi-Panel Subplots & Heatmaps

| Field | Details |
| --- | --- |
| **Date** | 16 July 2026 (Thursday) |
| **Training Week** | Week 4 |
| **Phase** | Learning Phase – Matplotlib |
| **Organization** | Sortiq Solutions Pvt. Ltd. |

## Objectives
- Examine relationships between two continuous metrics using scatter plots.
- Arrange multiple visualizations in a single figure using `plt.subplots(nrows, ncols)`.
- Render matrix data such as confusion matrices using `imshow()` and annotations.

## Topics Covered
- Scatter plots (`ax.scatter`) with color mapping, marker sizing, and transparency (`alpha`)
- Multi-panel dashboards using `fig, axes = plt.subplots(1, 2)` or `2x2` grids
- Heatmap visualization with `ax.imshow()`, colorbars, and cell text annotations (`ax.text`)

## Practical Work & Implementation
- Created a scatter plot comparing Flesch readability scores against ML confidence scores.
- Built a 2x2 summary dashboard figure combining bar, histogram, scatter, and trend plots.
- Implemented a confusion matrix heatmap helper for model evaluation.

```python
fig, ax = plt.subplots()
im = ax.imshow(cm, cmap="Blues")
for i in range(cm.shape[0]):
    for j in range(cm.shape[1]):
        ax.text(j, i, str(cm[i, j]), ha="center", va="center")
```

## Key Takeaways
- Annotated heatmaps make classification errors (False Positives vs False Negatives) immediately visible.
- Subplots consolidate related diagnostics into one cohesive visual summary.

---
[← Day 18](Day%2018.md) | [Index (readme.md)](readme.md) | [Day 20 →](Day%2020.md)