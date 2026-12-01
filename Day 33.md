# Day 33 – Streamlit Web Application, Multi-Page UI & Custom Styling (app.py)

| Field | Details |
| --- | --- |
| **Date** | 05 August 2026 (Wednesday) |
| **Training Week** | Week 7 |
| **Phase** | Project Phase (Day 6 of 7) |
| **Organization** | Sortiq Solutions Pvt. Ltd. |

## Objectives
- Build the main Streamlit entry point (`app.py`) and multi-page sections (`pages/`).
- Implement Manual News Analysis, URL-Based News Analysis, Dashboard, Analysis History, Report Downloads, and User Feedback.
- Apply the custom dark glassmorphism theme via `inject_custom_css()`.

## Topics Covered
- Home Page overview and sidebar navigation (`Home`, `News Analysis`, `Dashboard`, `History`, `About`)
- News Analysis Page: dual input tabs (Manual headline+body vs URL scraping), prediction badge (`REAL`/`FAKE`/`MIXED`), confidence & credibility gauges, readability, sentiment, keyword flags, and word contributions
- Dashboard Page: KPI cards (`total`, `real_count`, `fake_count`, `avg_confidence`, `avg_credibility`, `feedback_accuracy`) and 7-day trend visualization
- History & Feedback: browsing past records, submitting correctness feedback (`log_feedback`), and downloading HTML/TXT/CSV reports
- Applying `inject_custom_css()` (`.glass-card`, `.badge-real`, `.badge-fake`, `.badge-mixed`, gradient action buttons)

## Practical Work & Implementation
- Assembled `app.py` and multi-page components in `pages/`, wiring UI actions to `analyze_article()`, `scrape_url()`, and `get_dashboard_stats()`.
- Verified responsive layout and glassmorphism styling across desktop viewport sizes.
- Tested downloading generated HTML/TXT/CSV reports directly from the Streamlit UI.

```python
inject_custom_css()
stats = get_dashboard_stats()
col1, col2, col3 = st.columns(3)
col1.metric("Total Analyzed", stats["total"])
col2.metric("Real News", stats["real_count"])
col3.metric("Fake News", stats["fake_count"])
```

## Key Takeaways
- Consistent glassmorphism CSS and color-coded status badges make ML metrics intuitive for non-technical users.
- Wiring the feedback loop straight into SQLite closes the loop for future model retraining.

---
[← Day 32](Day%2032.md) | [Index (readme.md)](readme.md) | [Day 34 →](Day%2034.md)