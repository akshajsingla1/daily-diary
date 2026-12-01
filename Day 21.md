# Day 21 – SQLite Database Fundamentals & Python sqlite3 Integration

| Field | Details |
| --- | --- |
| **Date** | 20 July 2026 (Monday) |
| **Training Week** | Week 5 |
| **Phase** | Learning Phase – Project Concepts |
| **Organization** | Sortiq Solutions Pvt. Ltd. |

## Objectives
- Understand relational database tables, primary keys, foreign keys, and SQLite's serverless architecture.
- Connect Python to SQLite via the built-in `sqlite3` module.
- Write parameterized SQL queries (`SELECT`, `INSERT`, `GROUP BY`, `JOIN`) safely.

## Topics Covered
- Relational schema design: `articles` table and `feedback` table with `FOREIGN KEY ... ON DELETE CASCADE`
- Using `sqlite3.connect()`, `conn.row_factory = sqlite3.Row`, and cursor execution
- Parameterized queries (`?` placeholders) to prevent SQL injection
- Aggregate SQL queries (`COUNT`, `AVG`, `SUM(CASE WHEN ... END)`, `date(created_at)`)

## Practical Work & Implementation
- Designed and tested a local SQLite database with `articles` and `feedback` tables.
- Wrote helper functions to insert records, retrieve recent entries (`ORDER BY created_at DESC LIMIT ?`), and compute dashboard statistics.
- Verified cascading deletes and `dict(row)` conversion using `sqlite3.Row`.

```python
import sqlite3

conn = sqlite3.connect("test.db")
conn.row_factory = sqlite3.Row
cur = conn.cursor()
cur.execute("SELECT COUNT(*) FROM articles WHERE prediction = ?", ("REAL",))
print(cur.fetchone()[0])
conn.close()
```

## Key Takeaways
- SQLite requires zero external server setup and integrates natively with Python, making it ideal for Streamlit apps.
- Always use `?` query parameters rather than string interpolation when inserting user-submitted text.

---
[← Day 20](Day%2020.md) | [Index (readme.md)](readme.md) | [Day 22 →](Day%2022.md)