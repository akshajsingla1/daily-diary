# Day 9 – NumPy Indexing, Slicing, Reshaping & Boolean Masking

| Field | Details |
| --- | --- |
| **Date** | 02 July 2026 (Thursday) |
| **Training Week** | Week 2 |
| **Phase** | Learning Phase – NumPy |
| **Organization** | Sortiq Solutions Pvt. Ltd. |

## Objectives
- Access and modify array subsets using 1D/2D indexing and slicing.
- Reshape, flatten, and combine arrays (`reshape`, `flatten`, `concatenate`, `vstack`, `hstack`).
- Filter arrays using boolean masks and `np.where()`.

## Topics Covered
- 1D and 2D slicing (`arr[row_slice, col_slice]`) and view vs copy behavior
- Reshaping arrays (`arr.reshape(-1, 1)`), `.ravel()`, and `.T` transpose
- Combining arrays: `np.concatenate`, `np.vstack`, `np.hstack`
- Boolean indexing (`arr[arr > threshold]`) and conditional selection via `np.where(cond, x, y)`

## Practical Work & Implementation
- Practiced slicing 2D feature matrices to extract specific rows (samples) and columns (features).
- Used boolean masks and `np.where()` to classify arrays of probability scores into binary labels (`1` for Real, `0` for Fake).
- Reshaped 1D arrays into column vectors (`(-1, 1)`) matching Scikit-learn input conventions.

```python
import numpy as np

probs = np.array([0.88, 0.32, 0.55, 0.19])
labels = np.where(probs >= 0.5, "REAL", "FAKE")
high_conf = probs[probs > 0.8]
```

## Key Takeaways
- Boolean masking and `np.where()` enable clean conditional transformations across entire arrays.
- Understanding `reshape(-1, 1)` is essential when passing 1D feature columns to ML estimators.

---
[← Day 8](Day%208.md) | [Index (readme.md)](readme.md) | [Day 10 →](Day%2010.md)