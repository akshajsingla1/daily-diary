# Day 10 – NumPy Statistical Functions, Aggregations & Broadcasting

| Field | Details |
| --- | --- |
| **Date** | 03 July 2026 (Friday) |
| **Training Week** | Week 2 |
| **Phase** | Learning Phase – NumPy |
| **Organization** | Sortiq Solutions Pvt. Ltd. |

## Objectives
- Compute descriptive statistics across entire arrays or along specific axes (`axis=0`, `axis=1`).
- Understand NumPy broadcasting rules for operations on arrays of different shapes.
- Generate reproducible random samples with `np.random.default_rng`.

## Topics Covered
- Aggregations: `np.sum`, `np.mean`, `np.median`, `np.std`, `np.var`, `np.min`, `np.max`, `np.argmax`
- Axis-wise operations (`axis=0` column-wise, `axis=1` row-wise)
- Broadcasting rules and scalar/vector alignment across 2D matrices
- Random number generation (`rng.integers`, `rng.normal`, `rng.choice`, setting seeds)

## Practical Work & Implementation
- Simulated a matrix of article metrics (readability, bias, confidence) and calculated column-wise means and standard deviations.
- Applied min-max scaling and z-score standardization using broadcasting.
- Used `np.argmax()` on simulated class probability arrays to pick predicted classes and confidence values.

```python
import numpy as np

class_probs = np.array([[0.15, 0.85], [0.72, 0.28]])
pred_indices = np.argmax(class_probs, axis=1)
confidences = np.max(class_probs, axis=1) * 100
```

## Key Takeaways
- `np.argmax(..., axis=1)` and `np.max(..., axis=1)` directly map ML probability matrices to predicted labels and confidence scores.
- Broadcasting makes feature normalization concise without writing nested loops.

---
[← Day 9](Day%209.md) | [Index (readme.md)](readme.md) | [Day 11 →](Day%2011.md)