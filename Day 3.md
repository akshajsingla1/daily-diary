# Day 3 – Strings, Text Manipulation & Regular Expressions

| Field | Details |
| --- | --- |
| **Date** | 24 June 2026 (Wednesday) |
| **Training Week** | Week 1 |
| **Phase** | Learning Phase – Basic Python |
| **Organization** | Sortiq Solutions Pvt. Ltd. |

## Objectives
- Understand Python string immutability, slicing, and built-in string methods.
- Learn pattern matching and text cleaning using the `re` module.
- Apply string normalization techniques relevant to text-based datasets.

## Topics Covered
- String indexing, slicing (`text[start:end:step]`), and immutability
- Common string methods: `.lower()`, `.upper()`, `.strip()`, `.split()`, `.join()`, `.replace()`
- Introduction to Regular Expressions (`re.sub`, `re.findall`, `re.match`, `re.split`)
- Matching URLs, HTML tags, punctuation, quotes, and extra whitespace with regex patterns

## Practical Work & Implementation
- Built a sample text cleaner that converts text to lowercase, strips URLs (`http/https`), removes HTML tags, and collapses multiple spaces.
- Practiced extracting quoted phrases and validating email format strings using `re.findall()` and `re.match()`.
- Tested regex patterns against noisy news snippets containing special symbols and line breaks.

```python
import re

raw = "Breaking News!! Visit https://example.com <br> Check this NOW!  "
cleaned = re.sub(r"http\S+|www\S+|<.*?>", "", raw.lower())
cleaned = re.sub(r"[^a-z0-9\s]", "", cleaned)
cleaned = re.sub(r"\s+", " ", cleaned).strip()
print(cleaned)
```

## Key Takeaways
- Consistent string normalization is critical before feeding text into any NLP or ML model.
- Regular expressions allow concise, deterministic removal of web scraping artifacts like HTML tags and URLs.

---
[← Day 2](Day%202.md) | [Index (readme.md)](readme.md) | [Day 4 →](Day%204.md)