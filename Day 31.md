# Day 31 – SQLite Database Layer & URL Web Scraper (utils.py Part 1)

| Field | Details |
| --- | --- |
| **Date** | 03 August 2026 (Monday) |
| **Training Week** | Week 7 |
| **Phase** | Project Phase (Day 4 of 7) |
| **Organization** | Sortiq Solutions Pvt. Ltd. |

## Objectives
- Implement persistent SQLite storage in `utils.py` (`database.db`).
- Build database CRUD and analytics functions for articles and user feedback.
- Implement `scrape_url(url)` using `requests` and `BeautifulSoup`.

## Topics Covered
- `init_db()` creating `articles` and `feedback` tables with foreign key constraints and automatic export directory creation
- CRUD helpers: `get_db_connection()`, `log_article()`, `log_feedback()`, `get_recent_articles()`, `get_article_by_id()`
- Dashboard aggregation in `get_dashboard_stats()`: total articles, real/fake counts, average confidence, average credibility, feedback accuracy, and 7-day trend
- URL extraction in `scrape_url(url)`: fetching HTML with custom `User-Agent`, parsing `<h1>`/`<title>` and `<p>` blocks (>30 chars)

## Practical Work & Implementation
- Implemented and tested `init_db()`, verifying schema creation in `database.db`.
- Inserted sample records and tested `get_dashboard_stats()` aggregation outputs and `get_recent_articles(limit=50)`.
- Tested `scrape_url()` against live news URLs as well as unreachable/non-200 URLs to confirm error messages return cleanly.

```python
def get_db_connection():
    conn = sqlite3.connect(DB_PATH)
    conn.row_factory = sqlite3.Row
    return conn
```

## Key Takeaways
- Centralizing database and scraping helpers in `utils.py` keeps Streamlit page files clean and focused on UI.
- Handling empty-database states in `get_dashboard_stats()` prevents `None` division errors on first launch.

---
[← Day 30](Day%2030.md) | [Index (readme.md)](readme.md) | [Day 32 →](Day%2032.md)