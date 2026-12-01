# Day 2 – Operators, Conditional Logic & Control Flow Loops

| Field | Details |
| --- | --- |
| **Date** | 23 June 2026 (Tuesday) |
| **Training Week** | Week 1 |
| **Phase** | Learning Phase – Basic Python |
| **Organization** | Sortiq Solutions Pvt. Ltd. |

## Objectives
- Master arithmetic, comparison, logical, and membership operators in Python.
- Implement branching logic using `if`, `elif`, and `else` statements.
- Automate repetitive tasks using `for` and `while` loops.

## Topics Covered
- Arithmetic (`+`, `-`, `*`, `/`, `//`, `%`, `**`), comparison (`==`, `!=`, `<`, `>`), and logical (`and`, `or`, `not`) operators
- Membership (`in`, `not in`) and identity (`is`) operators
- Conditional branching with `if` / `elif` / `else` and nested conditions
- `for` loops with `range()`, `enumerate()`, and iterable traversal
- `while` loops, `break`, `continue`, and `pass` control statements

## Practical Work & Implementation
- Built a menu-driven CLI calculator and a threshold-based score classifier (e.g., classifying scores into High, Medium, and Low tiers).
- Used `for` loops and `enumerate()` to iterate over sample headlines and count words exceeding a length threshold.
- Solved loop-based pattern and number filtering exercises to solidify control flow.

```python
score = 78.5
if score >= 52.0:
    label = "REAL"
elif score >= 45.0:
    label = "MIXED"
else:
    label = "FAKE"
print(f"Classification: {label}")
```

## Key Takeaways
- Clear conditional thresholds form the backbone of rule-based and hybrid scoring systems.
- Using `enumerate()` is cleaner and less error-prone than maintaining manual loop counters.

---
[← Day 1](Day%201.md) | [Index (readme.md)](readme.md) | [Day 3 →](Day%203.md)