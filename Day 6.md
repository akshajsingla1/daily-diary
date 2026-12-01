# Day 6 – File Handling, JSON/CSV Processing, OS Paths & Exception Handling

| Field | Details |
| --- | --- |
| **Date** | 29 June 2026 (Monday) |
| **Training Week** | Week 2 |
| **Phase** | Learning Phase – Basic Python |
| **Organization** | Sortiq Solutions Pvt. Ltd. |

## Objectives
- Read and write text, CSV, and JSON files safely using context managers (`with open(...)`).
- Manage file paths portably with the `os` module and timestamps with `datetime`.
- Handle runtime errors gracefully using `try`, `except`, `else`, and `finally`.

## Topics Covered
- File modes (`r`, `w`, `a`, UTF-8 encoding) and context managers
- Reading and writing structured data with `json` (`json.load`, `json.dump`) and `csv` (`csv.writer`, `csv.DictReader`)
- Path construction and directory creation using `os.path.join`, `os.path.exists`, and `os.makedirs(..., exist_ok=True)`
- Timestamps with `datetime.now().strftime()`
- Exception handling (`try` / `except Exception as e`) for missing files, malformed JSON, and I/O failures

## Practical Work & Implementation
- Created a script that loads a `keywords.json` dictionary, processes sample text, and exports results to both `.txt` and `.csv` files.
- Added `os.makedirs(..., exist_ok=True)` and `try/except` guards so missing directories or files fail gracefully.
- Generated timestamped log entries simulating report export tracking.

```python
import json, os

path = os.path.join("data", "keywords.json")
if os.path.exists(path):
    with open(path, "r", encoding="utf-8") as f:
        keywords = json.load(f)
```

## Key Takeaways
- Always specify `encoding='utf-8'` when reading or writing text and HTML/CSV files on Windows.
- Context managers (`with`) guarantee files are properly closed even when exceptions occur.

---
[← Day 5](Day%205.md) | [Index (readme.md)](readme.md) | [Day 7 →](Day%207.md)