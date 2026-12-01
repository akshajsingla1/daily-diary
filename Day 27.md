# Day 27 – Streamlit Framework, Custom CSS, Report Export & SMTP Concepts

| Field | Details |
| --- | --- |
| **Date** | 28 July 2026 (Tuesday) |
| **Training Week** | Week 6 |
| **Phase** | Learning Phase – Project Concepts |
| **Organization** | Sortiq Solutions Pvt. Ltd. |

## Objectives
- Build interactive web interfaces in Python using `streamlit` without writing a separate frontend.
- Create multi-page layouts, sidebars, forms, metrics, charts, and download buttons.
- Understand HTML/TXT/CSV report generation and SMTP email delivery basics (`smtplib`).

## Topics Covered
- Streamlit fundamentals: `st.set_page_config`, `st.title`, `st.text_input`, `st.text_area`, `st.button`, `st.columns`, `st.metric`
- Multi-page navigation (`pages/`), `st.sidebar`, and `st.session_state`
- Injecting custom dark glassmorphism CSS via `st.markdown(..., unsafe_allow_html=True)`
- File downloads via `st.download_button()` and email alerts via `smtplib` + `email.mime` with environment variable credentials

## Practical Work & Implementation
- Built a prototype 2-page Streamlit app with custom dark theme CSS, a text submission form, and a download button.
- Tested generating a styled HTML report and writing a simulated SMTP email log when environment credentials are absent.

```python
import streamlit as st

st.set_page_config(page_title="VerifyAI", layout="wide")
user_text = st.text_area("Paste news article text")
if st.button("Analyze"):
    st.success("Ready for pipeline integration!")
```

## Key Takeaways
- Streamlit enables rapid end-to-end deployment of Python ML systems with minimal boilerplate.
- Falling back to simulated email logs when SMTP credentials are unset keeps local demos safe and testable.

---
[← Day 26](Day%2026.md) | [Index (readme.md)](readme.md) | [Day 28 →](Day%2028.md)