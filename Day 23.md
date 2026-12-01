# Day 23 – NLP Concepts – Text Preprocessing, Readability & Sentiment

| Field | Details |
| --- | --- |
| **Date** | 22 July 2026 (Wednesday) |
| **Training Week** | Week 5 |
| **Phase** | Learning Phase – Project Concepts |
| **Organization** | Sortiq Solutions Pvt. Ltd. |

## Objectives
- Understand core Natural Language Processing (NLP) text preprocessing pipelines.
- Learn how Flesch Reading Ease and syllable estimation measure writing complexity.
- Understand lexicon-based sentiment, bias, sensationalism, and quote heuristics.

## Topics Covered
- Text normalization pipeline: lowercasing, URL/HTML stripping, punctuation removal, whitespace normalization
- Flesch Reading Ease formula: `206.835 - 1.015 * (words / sentences) - 84.6 * (syllables / words)`
- Heuristic syllable counting in English words
- Lexicon-based sentiment scoring (positive vs negative/sensationalist word counts) and quote detection

## Practical Work & Implementation
- Implemented and tested a syllable counter and Flesch readability calculator on formal news vs clickbait excerpts.
- Built a lexicon sentiment checker classifying articles as `Positive`, `Sensationalist/Negative`, or `Neutral`.
- Implemented a regex quote counter supporting both straight (`"..."`) and curly (`“...”`) quotes.

```python
score = 206.835 - (1.015 * (word_count / sentence_count)) - (84.6 * (syllable_count / word_count))
readability = round(max(0.0, min(100.0, score)), 2)
```

## Key Takeaways
- Combining statistical NLP heuristics (readability, quotes, bias keywords) with ML adds interpretability to predictions.
- Clamping scores between 0 and 100 keeps UI metrics consistent across edge-case inputs.

---
[← Day 22](Day%2022.md) | [Index (readme.md)](readme.md) | [Day 24 →](Day%2024.md)