# Day 22 – Web Scraping Fundamentals with Requests & BeautifulSoup

| Field | Details |
| --- | --- |
| **Date** | 21 July 2026 (Tuesday) |
| **Training Week** | Week 5 |
| **Phase** | Learning Phase – Project Concepts |
| **Organization** | Sortiq Solutions Pvt. Ltd. |

## Objectives
- Understand HTTP requests, status codes, headers (`User-Agent`), and timeouts.
- Parse HTML documents with `BeautifulSoup` (`bs4`) to extract headlines and body paragraphs.
- Handle network errors, non-200 responses, and empty pages safely.

## Topics Covered
- HTTP GET requests with `requests.get(url, headers=..., timeout=10)`
- Parsing HTML trees with `BeautifulSoup(response.content, 'html.parser')`
- Locating elements (`soup.find('h1')`, `soup.find('title')`, `soup.find_all('p')`)
- Filtering boilerplate paragraphs (e.g., keeping paragraphs longer than 30 characters)

## Practical Work & Implementation
- Tested fetching and parsing sample HTML pages and live news URLs using `requests` and `BeautifulSoup`.
- Implemented a `scrape_url(url)` prototype returning `(title, body_text)` or `(None, error_message)`.
- Tested timeout and invalid-URL exception handling.

```python
from bs4 import BeautifulSoup
import requests

resp = requests.get(url, headers={"User-Agent": "Mozilla/5.0"}, timeout=10)
soup = BeautifulSoup(resp.content, "html.parser")
title = (soup.find("h1") or soup.find("title")).get_text().strip()
paragraphs = [p.get_text().strip() for p in soup.find_all("p") if len(p.get_text().strip()) > 30]
```

## Key Takeaways
- Setting a realistic `User-Agent` header and `timeout` prevents hanging or blocked requests.
- Filtering short `<p>` tags removes navigation links and cookie banners from extracted news text.

---
[← Day 21](Day%2021.md) | [Index (readme.md)](readme.md) | [Day 23 →](Day%2023.md)