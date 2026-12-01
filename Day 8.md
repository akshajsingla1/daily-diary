# Day 8 – Introduction to NumPy, ndarrays & Vectorized Operations

| Field | Details |
| --- | --- |
| **Date** | 01 July 2026 (Wednesday) |
| **Training Week** | Week 2 |
| **Phase** | Learning Phase – NumPy |
| **Organization** | Sortiq Solutions Pvt. Ltd. |

## Objectives
- Understand why NumPy is faster and more memory-efficient than native Python lists for numerical data.
- Create NumPy arrays (`ndarray`) and inspect their attributes (`shape`, `ndim`, `dtype`, `size`).
- Perform element-wise vectorized arithmetic without explicit Python loops.

## Topics Covered
- Installing and importing NumPy (`import numpy as np`)
- Creating arrays with `np.array`, `np.zeros`, `np.ones`, `np.arange`, and `np.linspace`
- Inspecting array metadata: `.shape`, `.ndim`, `.size`, `.dtype`
- Vectorized element-wise operations (`+`, `-`, `*`, `/`, `**`) and performance comparison vs Python lists

## Practical Work & Implementation
- Created 1D and 2D arrays representing simulated feature vectors and confidence scores.
- Benchmarked summing and scaling 100,000 numbers using Python lists vs NumPy vectorized arrays.
- Converted Python lists of article word counts into typed NumPy arrays (`int32`, `float64`).

```python
import numpy as np

confidences = np.array([82.5, 64.0, 91.2, 47.8])
normalized = confidences / 100.0
print("Shape:", normalized.shape, "Dtype:", normalized.dtype)
```

## Key Takeaways
- Vectorization eliminates slow Python `for` loops over numerical arrays.
- NumPy arrays form the underlying data representation used by Pandas, Matplotlib, and Scikit-learn.

---
[← Day 7](Day%207.md) | [Index (readme.md)](readme.md) | [Day 9 →](Day%209.md)