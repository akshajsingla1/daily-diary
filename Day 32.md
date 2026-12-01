# Day 32 – Credibility Engine, Linguistic Metrics & Report Export (utils.py Part 2)

| Field | Details |
| --- | --- |
| **Date** | 04 August 2026 (Tuesday) |
| **Training Week** | Week 7 |
| **Phase** | Project Phase (Day 5 of 7) |
| **Organization** | Sortiq Solutions Pvt. Ltd. |

## Objectives
- Implement readability, sentiment, and quote-count linguistic analyzers in `utils.py`.
- Build the composite `analyze_article()` engine combining ML confidence with lexicon heuristics.
- Implement downloadable TXT, HTML, and CSV history report generators plus SMTP/simulated email reporting.

## Topics Covered
- Readability analysis (`count_syllables_in_word`, `calculate_readability` using Flesch Reading Ease)
- Sentiment classification (`analyze_sentiment`) and `count_quotes`
- Composite `analyze_article()`: computing `base_score`, subtracting capped sensationalism/bias penalties, adding credibility booster/quote bonuses, and classifying into `REAL` (>=52), `MIXED`/`SUSPICIOUS` (>=45), or `FAKE` (<45)
- Export helpers: `generate_text_report()`, `generate_html_report()`, `generate_csv_history_report()`, and `send_real_email_report()` / `simulate_email_sending()`

## Practical Work & Implementation
- Implemented `analyze_article()` and verified end-to-end logging of analyzed articles into SQLite.
- Generated sample `.txt`, `.html`, and `.csv` reports inside `reports/exported_reports/` and inspected formatting in browser and text editor.
- Tested `send_real_email_report()` fallback to `email_logs.txt` when SMTP environment variables are not set.

```python
penalty = min(sensationalism_score * 8.0, 30.0) + min(bias_score * 10.0, 30.0)
boost = min(booster_score * 10.0, 20.0) + min(quotes_count * 2.0, 10.0)
credibility_score = round(max(0.0, min(100.0, base_score - penalty + boost)), 2)
```

## Key Takeaways
- Hybridizing ML predictions with bounded credibility heuristics handles borderline or sensationalized articles better than ML alone.
- Supporting HTML, TXT, and CSV exports covers both single-article sharing and bulk audit histories.

---
[← Day 31](Day%2031.md) | [Index (readme.md)](readme.md) | [Day 33 →](Day%2033.md)