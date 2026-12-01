# Day 29 – Text Preprocessing Module (preprocess.py) & Keyword Lexicons

| Field | Details |
| --- | --- |
| **Date** | 30 July 2026 (Thursday) |
| **Training Week** | Week 6 |
| **Phase** | Project Phase (Day 2 of 7) |
| **Organization** | Sortiq Solutions Pvt. Ltd. |

## Objectives
- Implement the text normalization pipeline in `preprocess.py`.
- Author the weighted credibility lexicon in `data/keywords.json`.
- Validate preprocessing behavior across noisy manual inputs and scraped web articles.

## Topics Covered
- Implementing `clean_text()` in `preprocess.py`: lowercase conversion, URL & HTML tag stripping, punctuation removal, and whitespace normalization
- Designing `data/keywords.json` with three weighted categories: `sensationalism`, `bias`, and `credibility_boosters` (including multi-word phrases)
- Unit-testing edge cases: empty strings, `None` values, HTML entities, and excessive punctuation

## Practical Work & Implementation
- Wrote `preprocess.py` with `clean_text()` and verified consistent output across sample real, fake, and scraped news texts.
- Populated `data/keywords.json` with weighted sensationalist, biased, and credibility-boosting words/phrases.
- Verified `load_keywords()` handles missing or valid JSON paths cleanly.

```python
def clean_text(text: str) -> str:
    if not text:
        return ""
    text = text.lower()
    text = re.sub(r"http\S+|www\.\S+|<.*?>", " ", text)
    text = re.sub(r"[^a-z0-9\s]", " ", text)
    return re.sub(r"\s+", " ", text).strip()
```

## Key Takeaways
- Using identical preprocessing logic during training and live inference prevents train/serve skew.
- Externalizing keyword weights into `data/keywords.json` allows easy tuning without editing Python code.

---
[← Day 28](Day%2028.md) | [Index (readme.md)](readme.md) | [Day 30 →](Day%2030.md)