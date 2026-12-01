# Industrial Training Daily Report (22 June – 06 August 2026)

A day-by-day industrial training log covering **34 working days** (Monday–Friday, excluding weekends) from **22 June 2026 to 06 August 2026**, progressing from Python fundamentals, NumPy, Pandas, Matplotlib, and applied NLP/ML/Web concepts to a **7-day capstone project: Fake News Detection Using Machine Learning (VerifyAI)**.

---

## Training Details

| Attribute | Details |
| --- | --- |
| **Trainee** | Akshaj Singla (`2434908`) |
| **Institution** | Guru Nanak Dev Engineering College (GNDEC), Ludhiana, Punjab |
| **Department / Project In-charge** | Department of Applied Science (CSE) — Prof. Kamaldeep Kaur |
| **Training Organization** | Sortiq Solutions Pvt. Ltd. |
| **Company Mentor / GM** | Ms. Priyanka (Mentor) / Mr. Gurbej Singh (General Manager) |
| **Training Period** | 22 June 2026 – 06 August 2026 (34 Working Days, Mon–Fri) |
| **Reference Project** | Fake News Detection Using Machine Learning (`Demo report .docx`) |

---

## Curriculum & Schedule Breakdown

| Phase | Days | Date Range | Duration | Focus Areas |
| --- | --- | --- | --- | --- |
| **1. Basic Python** | Day 1 – Day 7 | 22 June – 30 June 2026 | 7 days | Syntax, control flow, strings & regex, data structures, functions, file I/O (JSON/CSV), exceptions, OOP, `venv` |
| **2. NumPy** | Day 8 – Day 11 | 01 July – 06 July 2026 | 4 days | `ndarray`, vectorization, indexing/slicing, broadcasting, aggregations, linear algebra basics |
| **3. Pandas** | Day 12 – Day 16 | 07 July – 13 July 2026 | 5 days | Series & DataFrames, `.loc`/`.iloc`, cleaning nulls/duplicates, `.str` methods, `groupby`, EDA on news data |
| **4. Matplotlib** | Day 17 – Day 20 | 14 July – 17 July 2026 | 4 days | Line, bar, histogram, pie, scatter plots, subplots, confusion matrix heatmaps, dataset visualizations |
| **5. Project Concepts** | Day 21 – Day 27 | 20 July – 28 July 2026 | 7 days | SQLite (`sqlite3`), web scraping (`requests`, `BeautifulSoup`), NLP & Flesch readability, TF-IDF + Logistic Regression, `joblib`, Streamlit & SMTP |
| **6. Capstone Project (7 Days)** | Day 28 – Day 34 | 29 July – 06 August 2026 | 7 days | End-to-end build of **VerifyAI – Fake News Detection System** |

---

## Reference Project Summary: Fake News Detection (VerifyAI)

Built during **Days 28–34** based on the architecture documented in `Demo report .docx`:

- **Core Stack:** Python 3.10+, Streamlit, Scikit-learn (`TfidfVectorizer`, `LogisticRegression`), Pandas, NumPy, BeautifulSoup4, Requests, SQLite.
- **Project Structure:**
  - `app.py` & `pages/` — Multi-page Streamlit web interface (Home, News Analysis, Dashboard, History, About) with dark glassmorphism styling.
  - `preprocess.py` — Text cleaning (`clean_text()`: lowercasing, URL/HTML/punctuation/whitespace normalization).
  - `detector.py` — ML classification (`predict_news()` returning `REAL`/`FAKE`, confidence score, and feature contributions).
  - `utils.py` — SQLite persistence (`articles` & `feedback` tables), URL scraping (`scrape_url()`), Flesch readability, sentiment analysis, quote counting, composite credibility engine (`analyze_article()`), TXT/HTML/CSV report exporters, and simulated/SMTP email reporting.
  - `data/keywords.json`, `models/`, `reports/` — Credibility lexicons, trained model artifacts, and exported reports.

---

## Day-by-Day Index

| Day | Date | Weekday | Phase | Report Focus | Link |
| --- | --- | --- | --- | --- | --- |
| Day 1 | 22 June 2026 | Monday | Basic Python | Training Orientation, Environment Setup & Python Basics | [Day 1.md](Day%201.md) |
| Day 2 | 23 June 2026 | Tuesday | Basic Python | Operators, Conditional Logic & Control Flow Loops | [Day 2.md](Day%202.md) |
| Day 3 | 24 June 2026 | Wednesday | Basic Python | Strings, Text Manipulation & Regular Expressions | [Day 3.md](Day%203.md) |
| Day 4 | 25 June 2026 | Thursday | Basic Python | Core Data Structures – Lists, Tuples, Sets & Dictionaries | [Day 4.md](Day%204.md) |
| Day 5 | 26 June 2026 | Friday | Basic Python | Functions, Scope, Comprehensions & Built-in Utilities | [Day 5.md](Day%205.md) |
| Day 6 | 29 June 2026 | Monday | Basic Python | File Handling, JSON/CSV Processing, OS Paths & Exception Handling | [Day 6.md](Day%206.md) |
| Day 7 | 30 June 2026 | Tuesday | Basic Python | Object-Oriented Programming, Modules & Virtual Environments | [Day 7.md](Day%207.md) |
| Day 8 | 01 July 2026 | Wednesday | NumPy | Introduction to NumPy, `ndarray`s & Vectorized Operations | [Day 8.md](Day%208.md) |
| Day 9 | 02 July 2026 | Thursday | NumPy | NumPy Indexing, Slicing, Reshaping & Boolean Masking | [Day 9.md](Day%209.md) |
| Day 10 | 03 July 2026 | Friday | NumPy | NumPy Statistical Functions, Aggregations & Broadcasting | [Day 10.md](Day%2010.md) |
| Day 11 | 06 July 2026 | Monday | NumPy | NumPy Linear Algebra Basics & Vector Similarity Practice | [Day 11.md](Day%2011.md) |
| Day 12 | 07 July 2026 | Tuesday | Pandas | Introduction to Pandas – Series, DataFrames & Data Loading | [Day 12.md](Day%2012.md) |
| Day 13 | 08 July 2026 | Wednesday | Pandas | Pandas Indexing, Selection, Filtering & Sorting | [Day 13.md](Day%2013.md) |
| Day 14 | 09 July 2026 | Thursday | Pandas | Data Cleaning – Missing Values, Duplicates & String Operations | [Day 14.md](Day%2014.md) |
| Day 15 | 10 July 2026 | Friday | Pandas | Data Transformation, GroupBy Aggregations & Merging | [Day 15.md](Day%2015.md) |
| Day 16 | 13 July 2026 | Monday | Pandas | Exploratory Data Analysis (EDA) on Sample News Datasets | [Day 16.md](Day%2016.md) |
| Day 17 | 14 July 2026 | Tuesday | Matplotlib | Introduction to Matplotlib – Line Plots, Styling & Saving Figures | [Day 17.md](Day%2017.md) |
| Day 18 | 15 July 2026 | Wednesday | Matplotlib | Bar Charts, Histograms & Pie Charts for Data Distributions | [Day 18.md](Day%2018.md) |
| Day 19 | 16 July 2026 | Thursday | Matplotlib | Scatter Plots, Multi-Panel Subplots & Heatmaps | [Day 19.md](Day%2019.md) |
| Day 20 | 17 July 2026 | Friday | Matplotlib | Data Visualization Mini-Project – News Dataset Insights | [Day 20.md](Day%2020.md) |
| Day 21 | 20 July 2026 | Monday | Project Concepts | SQLite Database Fundamentals & Python `sqlite3` Integration | [Day 21.md](Day%2021.md) |
| Day 22 | 21 July 2026 | Tuesday | Project Concepts | Web Scraping Fundamentals with Requests & BeautifulSoup | [Day 22.md](Day%2022.md) |
| Day 23 | 22 July 2026 | Wednesday | Project Concepts | NLP Concepts – Text Preprocessing, Readability & Sentiment | [Day 23.md](Day%2023.md) |
| Day 24 | 23 July 2026 | Thursday | Project Concepts | Machine Learning Fundamentals & Supervised Classification | [Day 24.md](Day%2024.md) |
| Day 25 | 24 July 2026 | Friday | Project Concepts | TF-IDF Vectorization & Logistic Regression Classification | [Day 25.md](Day%2025.md) |
| Day 26 | 27 July 2026 | Monday | Project Concepts | Confidence Scoring, Feature Contributions & Model Persistence | [Day 26.md](Day%2026.md) |
| Day 27 | 28 July 2026 | Tuesday | Project Concepts | Streamlit Framework, Custom CSS, Report Export & SMTP Concepts | [Day 27.md](Day%2027.md) |
| Day 28 | 29 July 2026 | Wednesday | Project (Day 1/7) | Project Kickoff – Requirement Analysis, Architecture & Dataset Setup | [Day 28.md](Day%2028.md) |
| Day 29 | 30 July 2026 | Thursday | Project (Day 2/7) | Text Preprocessing Module (`preprocess.py`) & Keyword Lexicons | [Day 29.md](Day%2029.md) |
| Day 30 | 31 July 2026 | Friday | Project (Day 3/7) | ML Pipeline Training & Detector Module (`detector.py`) | [Day 30.md](Day%2030.md) |
| Day 31 | 03 August 2026 | Monday | Project (Day 4/7) | SQLite Database Layer & URL Web Scraper (`utils.py` Part 1) | [Day 31.md](Day%2031.md) |
| Day 32 | 04 August 2026 | Tuesday | Project (Day 5/7) | Credibility Engine, Linguistic Metrics & Report Export (`utils.py` Part 2) | [Day 32.md](Day%2032.md) |
| Day 33 | 05 August 2026 | Wednesday | Project (Day 6/7) | Streamlit Web Application, Multi-Page UI & Custom Styling (`app.py`) | [Day 33.md](Day%2033.md) |
| Day 34 | 06 August 2026 | Thursday | Project (Day 7/7) | End-to-End Testing, Debugging, Documentation & Project Finalization | [Day 34.md](Day%2034.md) |
