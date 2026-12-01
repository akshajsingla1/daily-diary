# Day 24 – Machine Learning Fundamentals & Supervised Classification

| Field | Details |
| --- | --- |
| **Date** | 23 July 2026 (Thursday) |
| **Training Week** | Week 5 |
| **Phase** | Learning Phase – Project Concepts |
| **Organization** | Sortiq Solutions Pvt. Ltd. |

## Objectives
- Understand the supervised Machine Learning workflow: features, labels, training, and inference.
- Learn train/test splitting, overfitting vs generalization, and stratification.
- Interpret classification metrics: accuracy, precision, recall, F1-score, and confusion matrix.

## Topics Covered
- Supervised vs unsupervised learning and binary/multi-class text classification
- `train_test_split(..., test_size=0.2, random_state=42, stratify=y)`
- Avoiding data leakage (fitting transformers on training data only)
- Evaluation metrics via `sklearn.metrics`: `accuracy_score`, `classification_report`, `confusion_matrix`

## Practical Work & Implementation
- Installed `scikit-learn` and practiced splitting labeled tabular/text datasets into 80% training and 20% testing subsets.
- Calculated precision, recall, and F1-score manually from a sample confusion matrix and verified with `classification_report()`.

```python
from sklearn.model_selection import train_test_split
from sklearn.metrics import accuracy_score, classification_report

X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42, stratify=y)
```

## Key Takeaways
- Never fit vectorizers or scalers on the full dataset before splitting; fit only on `X_train`.
- Accuracy alone can mislead on imbalanced datasets, so precision, recall, and F1-score must also be checked.

---
[← Day 23](Day%2023.md) | [Index (readme.md)](readme.md) | [Day 25 →](Day%2025.md)