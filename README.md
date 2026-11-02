# AI-Generated Text Detection (NLP Mini Project)

> **Can a machine tell if a text was written by a human or an AI?** This project answers that question with **98.9%+ accuracy** using two completely different approaches — and lets you test it yourself in a live web app.

---

## Overview

A binary text classification system that detects whether a piece of text is **Human-written (Class 0)** or **AI-generated (Class 1)**.

The project compares **two competing paradigms** head-to-head:

| Approach | Model | Why It Matters |
|----------|-------|----------------|
| Traditional ML | Logistic Regression + TF-IDF | Fast, lightweight, interpretable |
| Deep Learning | LSTM + Word Embeddings | Captures sequence & context |

Both models were trained on the **same clean data split** — no shortcuts, no data leakage.

---

## Dataset

| Property | Detail |
|----------|--------|
| **Source** | AI vs Human Text Dataset (Kaggle) |
| **Samples** | 65,210 (nearly perfectly balanced) |
| **Classes** | `0` = Human · `1` = AI |
| **Challenge** | Subtle stylistic patterns, not obvious keywords |

---

## Technologies Used

- **Languages & Core:** Python, Scikit-Learn, TensorFlow/Keras
- **NLP:** NLTK, TF-IDF, CountVectorizer, Lemmatization, Stopword Removal
- **Deep Learning:** LSTM + Embedding Layer
- **Deployment:** Gradio (live shareable web app)

---

## Results

| Model | Accuracy | F1-Score |
|-------|:--------:|:--------:|
| Logistic Regression (ML) | **98.94%** | **98.95%** |
| LSTM (DL) | **99.06%** | **99.07%** |

> **Key Insight:** The LSTM edges out slightly — but the Logistic Regression model reaches *near-identical performance* at a fraction of the compute. That's a real-world engineering tradeoff, not just a leaderboard.

---

## What Makes This Project Different

Most student NLP projects stop at accuracy. This one goes further:

- **Zero Data Leakage** — Vectorizers fit *only* on training data (a mistake many tutorials make)
- **Interpretable AI** — Extracts the top words that push predictions toward "AI" or "Human"
- **Honest Comparison** — ML vs DL benchmarked on identical splits
- **Live Demo** — Deploy and test in your browser, no setup required

---

## How to Run

1. **Clone or download** this repository.
2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
3. **Run the Jupyter Notebook** to walk through the full training pipeline — from raw data to saved models.
4. **Launch the web app** (final notebook cell) to test the model live:
   - Paste any text
   - Get instant prediction + confidence score
   - See the cleaned text the model actually "reads"

---

## Report

See **`NLP_Report.pdf`** for the complete academic write-up:
- Data exploration charts (class balance, length distribution, word clouds)
- Preprocessing pipeline breakdown
- Model training curves and evaluation analysis
- Feature importance visualization

---

## Why This Matters

As AI-generated content floods the internet, **detecting it reliably** becomes critical for:
- Academic integrity
- Content moderation
- Journalism & fact-checking
- Digital trust

This project shows that even **simple, efficient models** can achieve state-of-the-art results when the pipeline is built right.

---
NOT MY DATASET
