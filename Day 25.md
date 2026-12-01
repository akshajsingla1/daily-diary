# Day 25 – TF-IDF Vectorization & Logistic Regression Classification

| Field | Details |
| --- | --- |
| **Date** | 24 July 2026 (Friday) |
| **Training Week** | Week 5 |
| **Phase** | Learning Phase – Project Concepts |
| **Organization** | Sortiq Solutions Pvt. Ltd. |

## Objectives
- Understand how raw text is converted into numerical feature vectors using TF-IDF.
- Learn the mathematical intuition and hyperparameters of Logistic Regression for text classification.
- Build a `TfidfVectorizer` + `LogisticRegression` pipeline in `scikit-learn`.

## Topics Covered
- Bag-of-Words limitations vs TF-IDF (Term Frequency–Inverse Document Frequency)
- `TfidfVectorizer` parameters: `max_features`, `ngram_range`, `stop_words='english'`, `sublinear_tf`
- Logistic Regression (`LogisticRegression(max_iter=1000)`): sigmoid probability output and L2 regularization (`C`)
- Inspecting model coefficients (`coef_`) to see which words push predictions toward REAL or FAKE

## Practical Work & Implementation
- Trained a baseline `TfidfVectorizer` + `LogisticRegression` classifier on a sample news dataset.
- Measured training vs test accuracy and plotted the confusion matrix using Matplotlib.
- Extracted the top positive and negative coefficient words influencing model decisions.

```python
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.linear_model import LogisticRegression

vectorizer = TfidfVectorizer(stop_words="english", max_features=10000, ngram_range=(1, 2))
X_train_vec = vectorizer.fit_transform(X_train)
model = LogisticRegression(max_iter=1000)
model.fit(X_train_vec, y_train)
```

## Key Takeaways
- TF-IDF + Logistic Regression is fast, lightweight, highly accurate on news text, and directly interpretable.
- Including bigrams (`ngram_range=(1, 2)`) helps capture suspicious two-word phrases.

---
[← Day 24](Day%2024.md) | [Index (readme.md)](readme.md) | [Day 26 →](Day%2026.md)