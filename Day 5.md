# Day 5 – Functions, Scope, Comprehensions & Built-in Utilities

| Field | Details |
| --- | --- |
| **Date** | 26 June 2026 (Friday) |
| **Training Week** | Week 1 |
| **Phase** | Learning Phase – Basic Python |
| **Organization** | Sortiq Solutions Pvt. Ltd. |

## Objectives
- Write modular, reusable functions with default arguments and clear return values.
- Understand variable scope (LEGB rule) and docstrings.
- Use list/dictionary comprehensions and lambda functions concisely.

## Topics Covered
- Defining functions (`def`), positional/keyword arguments, `*args`, `**kwargs`, and default parameters
- Returning single and multiple values (tuples and dictionaries)
- Variable scope: local, enclosing, global, and built-in
- List and dictionary comprehensions with conditional filtering
- Anonymous `lambda` functions with `sorted()`, `map()`, and `filter()`

## Practical Work & Implementation
- Refactored earlier text cleaning and syllable-counting logic into standalone reusable functions with docstrings.
- Used list comprehensions to filter out short sentences and noisy tokens.
- Sorted word-weight pairs using `sorted(..., key=lambda x: x[1], reverse=True)`.

```python
def tokenize(text: str, min_len: int = 2) -> list[str]:
    """Split text into lowercase tokens meeting minimum length."""
    return [w for w in text.lower().split() if len(w) >= min_len]
```

## Key Takeaways
- Modular functions keep code testable, readable, and easy to organize into separate `.py` modules later.
- Comprehensions replace verbose loops for straightforward transformations.

---
[← Day 4](Day%204.md) | [Index (readme.md)](readme.md) | [Day 6 →](Day%206.md)