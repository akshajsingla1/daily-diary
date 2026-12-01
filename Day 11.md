# Day 11 – NumPy Linear Algebra Basics & Vector Similarity Practice

| Field | Details |
| --- | --- |
| **Date** | 06 July 2026 (Monday) |
| **Training Week** | Week 3 |
| **Phase** | Learning Phase – NumPy |
| **Organization** | Sortiq Solutions Pvt. Ltd. |

## Objectives
- Understand dot products, vector norms, and matrix multiplication in NumPy.
- Relate linear algebra operations to TF-IDF vectors and linear classifiers like Logistic Regression.
- Complete consolidated NumPy problem sets.

## Topics Covered
- Dot product (`np.dot` and `@` operator) and matrix-vector multiplication
- Vector magnitudes / L2 norms (`np.linalg.norm`) and cosine similarity
- Weighted linear combinations (`w · x + b`) in classification models
- Handling `NaN` / `inf` safely (`np.isnan`, `np.nanmean`)

## Practical Work & Implementation
- Implemented a cosine similarity helper in NumPy to compare two simulated document frequency vectors.
- Computed linear decision scores (`w · x + b`) and passed them through a NumPy sigmoid function `1 / (1 + exp(-z))`.
- Verified numerical stability with `np.clip()`.

```python
import numpy as np

def sigmoid(z):
    return 1.0 / (1.0 + np.exp(-np.clip(z, -500, 500)))

weights = np.array([1.2, -0.8, 0.5])
features = np.array([0.4, 0.9, 0.2])
prob = sigmoid(weights @ features + 0.1)
```

## Key Takeaways
- Logistic Regression computes a weighted dot product of input features followed by the sigmoid function to produce probabilities.
- Understanding dot products demystifies how TF-IDF word weights drive predictions.

---
[← Day 10](Day%2010.md) | [Index (readme.md)](readme.md) | [Day 12 →](Day%2012.md)