# Day 30 – ML Pipeline Training & Detector Module (detector.py)

| Field | Details |
| --- | --- |
| **Date** | 31 July 2026 (Friday) |
| **Training Week** | Week 6 |
| **Phase** | Project Phase (Day 3 of 7) |
| **Organization** | Sortiq Solutions Pvt. Ltd. |

## Objectives
- Train the TF-IDF Vectorizer and Logistic Regression classifier on the prepared news dataset.
- Evaluate model performance using accuracy, classification report, and confusion matrix plots.
- Implement `predict_news(title, text)` in `detector.py` and persist trained artifacts in `models/`.

## Topics Covered
- Combining headline (`title`) and body (`text`) features passed through `clean_text()`
- Fitting `TfidfVectorizer` and `LogisticRegression` on the training split
- Evaluating test set metrics and inspecting misclassified examples
- Implementing `predict_news()` to return `prediction` (`REAL`/`FAKE`), percentage `confidence`, and top word `contributions`

## Practical Work & Implementation
- Trained the TF-IDF + Logistic Regression pipeline and saved the serialized vectorizer and classifier into `models/`.
- Plotted confusion matrix and metric summaries using Matplotlib to verify model precision and recall on both classes.
- Built and tested `detector.py`'s `predict_news(title, text)` on sample real and fabricated news headlines.

```python
def predict_news(title: str, text: str) -> dict:
    combined = clean_text(f"{title or ''} {text or ''}")
    vec = vectorizer.transform([combined])
    probs = model.predict_proba(vec)[0]
    pred_idx = int(np.argmax(probs))
    prediction = model.classes_[pred_idx]
    confidence = round(float(probs[pred_idx]) * 100.0, 2)
    return {"prediction": prediction, "confidence": confidence, "contributions": contributions}
```

## Key Takeaways
- TF-IDF + Logistic Regression achieves fast sub-second predictions suitable for interactive web usage.
- Returning both class label and probability confidence enables nuanced downstream credibility scoring.

---
[← Day 29](Day%2029.md) | [Index (readme.md)](readme.md) | [Day 31 →](Day%2031.md)