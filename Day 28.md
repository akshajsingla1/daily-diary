# Day 28 – Project Kickoff – Requirement Analysis, Architecture & Dataset Setup

| Field | Details |
| --- | --- |
| **Date** | 29 July 2026 (Wednesday) |
| **Training Week** | Week 6 |
| **Phase** | Project Phase (Day 1 of 7) |
| **Organization** | Sortiq Solutions Pvt. Ltd. |

## Objectives
- Finalize requirements and system architecture for **Fake News Detection Using Machine Learning (VerifyAI)**.
- Scaffold the modular project directory structure and dependency manifest.
- Acquire, inspect, and prepare the training dataset of real and fake news articles.

## Topics Covered
- Requirement analysis: manual text & URL input, Real/Fake/Mixed/Suspicious classification, credibility scoring, SQLite history, dashboard, feedback, and HTML/TXT/CSV export
- Modular project structure (`app.py`, `detector.py`, `preprocess.py`, `utils.py`, `database.db`, `requirements.txt`, `data/`, `models/`, `pages/`, `reports/`)
- System workflow design from input -> scraping -> preprocessing -> TF-IDF + Logistic Regression -> credibility heuristics -> SQLite storage
- Dataset curation and cleaning with Pandas

## Practical Work & Implementation
- Initialized the `Fake-News-Detection/` project workspace and created `requirements.txt` (`streamlit`, `scikit-learn`, `pandas`, `numpy`, `beautifulsoup4`, `requests`).
- Prepared the `data/`, `models/`, `pages/`, and `reports/exported_reports/` directories.
- Cleaned and merged training data samples, checking class balance and removing duplicates/null entries.

```text
Fake-News-Detection/
├── app.py
├── detector.py
├── preprocess.py
├── utils.py
├── database.db
├── requirements.txt
├── README.md
├── data/
├── models/
├── pages/
└── reports/
```

## Key Takeaways
- Separating preprocessing, ML inference, utilities/DB, and UI into distinct modules prevents spaghetti code during rapid development.
- A clean, balanced dataset is the single biggest driver of downstream classifier reliability.

---
[← Day 27](Day%2027.md) | [Index (readme.md)](readme.md) | [Day 29 →](Day%2029.md)