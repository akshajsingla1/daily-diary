# Day 17 – Introduction to Matplotlib – Line Plots, Styling & Saving Figures

| Field | Details |
| --- | --- |
| **Date** | 14 July 2026 (Tuesday) |
| **Training Week** | Week 4 |
| **Phase** | Learning Phase – Matplotlib |
| **Organization** | Sortiq Solutions Pvt. Ltd. |

## Objectives
- Understand Matplotlib's `pyplot` interface (`plt`) and Figure/Axes architecture (`fig, ax`).
- Create customized line plots with titles, axis labels, legends, and grids.
- Export high-resolution plots to PNG files.

## Topics Covered
- `import matplotlib.pyplot as plt` and Figure vs Axes objects (`fig, ax = plt.subplots()`)
- Line plots (`ax.plot()`), colors, linestyles, markers, and line widths
- Adding titles, axis labels, legends, gridlines, and tick formatting
- Saving plots cleanly with `plt.tight_layout()` and `fig.savefig(..., dpi=300)`

## Practical Work & Implementation
- Plotted simulated daily article analysis counts (Real vs Fake trends over 7 days).
- Customized dark/light figure styling, axis ticks, and clear legends.
- Exported sample trend charts as PNG files.

```python
import matplotlib.pyplot as plt

days = ["Mon", "Tue", "Wed", "Thu", "Fri"]
real_cnt = [12, 18, 15, 22, 19]
fake_cnt = [8, 11, 14, 9, 10]

fig, ax = plt.subplots(figsize=(8, 4))
ax.plot(days, real_cnt, marker="o", label="Real")
ax.plot(days, fake_cnt, marker="s", label="Fake")
ax.set_title("Daily Verified Articles Trend")
ax.legend()
plt.tight_layout()
```

## Key Takeaways
- Using `fig, ax = plt.subplots()` gives explicit control over layout and multi-chart composition.
- Clear labels, titles, and legends turn raw numbers into readable reports.

---
[← Day 16](Day%2016.md) | [Index (readme.md)](readme.md) | [Day 18 →](Day%2018.md)