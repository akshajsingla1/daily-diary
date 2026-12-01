# Day 7 – Object-Oriented Programming, Modules & Virtual Environments

| Field | Details |
| --- | --- |
| **Date** | 30 June 2026 (Tuesday) |
| **Training Week** | Week 2 |
| **Phase** | Learning Phase – Basic Python |
| **Organization** | Sortiq Solutions Pvt. Ltd. |

## Objectives
- Understand classes, objects, `__init__`, instance attributes, and methods.
- Organize multi-file Python projects using modules and imports.
- Manage project dependencies cleanly using virtual environments (`venv`) and `requirements.txt`.

## Topics Covered
- OOP concepts: classes, instances, encapsulation, and `__init__` constructors
- Creating and importing custom modules (`from module import func`)
- Using `__name__ == '__main__'` entry guards for script vs module execution
- Creating Python virtual environments (`python -m venv venv`) and installing packages via `pip`
- Pinning and documenting dependencies in `requirements.txt`

## Practical Work & Implementation
- Built a multi-file Python mini-project splitting helper functions (`helpers.py`) from the main script (`main.py`).
- Implemented an `ArticleRecord` class to encapsulate article title, text, and computed scores.
- Created a practice virtual environment and practiced exporting `pip freeze > requirements.txt`.

```python
class ArticleRecord:
    def __init__(self, title: str, text: str):
        self.title = title
        self.text = text

    def word_count(self) -> int:
        return len(self.text.split())
```

## Key Takeaways
- Splitting code into focused modules (preprocessing, model, utilities, UI) keeps larger projects maintainable.
- Virtual environments isolate project dependencies and prevent version conflicts.

---
[← Day 6](Day%206.md) | [Index (readme.md)](readme.md) | [Day 8 →](Day%208.md)