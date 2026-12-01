# Day 26 – Confidence Scoring, Feature Contributions & Model Persistence

| Field | Details |
| --- | --- |
| **Date** | 27 July 2026 (Monday) |
| **Training Week** | Week 6 |
| **Phase** | Learning Phase – Project Concepts |
| **Organization** | Sortiq Solutions Pvt. Ltd. |

## Objectives
- Extract calibrated prediction probabilities using `model.predict_proba()`.
- Compute per-article word contributions to explain why a model predicted REAL or FAKE.
- Save and reload trained vectorizers and models using `joblib` / `pickle`.

## Topics Covered
- Using `predict()` vs `predict_proba()` to obtain percentage confidence scores
- Mapping TF-IDF vector weights × Logistic Regression `coef_` to generate explainable word contributions
- Serializing artifacts (`vectorizer.pkl`, `model.pkl`) with `joblib.dump()` / `pickle.dump()`
- Designing a clean `predict_news(title, text)` inference interface

## Practical Work & Implementation
- Wrote a prototype `predict_news()` function returning `prediction`, `confidence`, and top contributing words.
- Saved the trained TF-IDF vectorizer and Logistic Regression model to disk, reloaded them in a separate script, and verified identical predictions.

```python
import joblib

joblib.dump(vectorizer, "vectorizer.pkl")
joblib.dump(model, "model.pkl")

probs = model.predict_proba(X_input)[0]
confidence = round(float(max(probs) * 100), 2)
```

## Key Takeaways
- Persisting trained models avoids retraining on every web request and makes the Streamlit app respond instantly.
- Feature contribution breakdowns build user trust by showing which words triggered the classification.

---
[← Day 25](Day%2025.md) | [Index (readme.md)](readme.md) | [Day 27 →](Day%2027.md)