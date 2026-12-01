# Day 4 – Core Data Structures – Lists, Tuples, Sets & Dictionaries

| Field | Details |
| --- | --- |
| **Date** | 25 June 2026 (Thursday) |
| **Training Week** | Week 1 |
| **Phase** | Learning Phase – Basic Python |
| **Organization** | Sortiq Solutions Pvt. Ltd. |

## Objectives
- Understand the properties and use cases of Python's four built-in collection types.
- Perform CRUD operations, sorting, and lookups efficiently.
- Use sets for fast lexicon matching and dictionaries for structured records.

## Topics Covered
- Lists: mutability, slicing, `.append()`, `.extend()`, `.pop()`, `.sort()`, and `sorted()`
- Tuples: immutability, unpacking, and returning multiple values from functions
- Sets: uniqueness, union/intersection/difference, and `O(1)` membership lookup for keyword/sentiment lexicons
- Dictionaries: key-value mapping, `.get()`, `.items()`, `.keys()`, `.values()`, and nested dictionaries

## Practical Work & Implementation
- Implemented a word frequency counter using a dictionary.
- Used Python sets (`pos_words`, `neg_words`) to count positive and negative words in sample news paragraphs.
- Stored multiple article records as a list of dictionaries and queried them by category.

```python
pos_words = {"growth", "success", "discovery", "benefit"}
tokens = ["new", "discovery", "brings", "growth"]
pos_hits = sum(1 for w in tokens if w in pos_words)
print(f"Positive word hits: {pos_hits}")
```

## Key Takeaways
- Choosing the right data structure improves both readability and lookup speed.
- Dictionaries mirror JSON objects, making them ideal for configuration and API/model outputs.

---
[← Day 3](Day%203.md) | [Index (readme.md)](readme.md) | [Day 5 →](Day%205.md)