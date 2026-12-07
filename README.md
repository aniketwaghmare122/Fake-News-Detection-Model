<div align="center">

# 🕵️‍♂️ TruthLens — Fake News Detection Model

**Separating signal from noise in milliseconds.**

![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-Web%20App-000000?style=for-the-badge&logo=flask&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-TF--IDF%20%7C%20LogReg-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Accuracy](https://img.shields.io/badge/Accuracy-85%25-2EA44F?style=for-the-badge)

*A lightweight machine learning web app powered by **TF-IDF** and **Logistic Regression** that classifies news articles as **Fake** or **Legitimate**—cutting simulated fact-checking time by **60%**.*

</div>

---

## 🎯 Why This Exists

Misinformation spreads faster than manual fact-checking can keep up. **TruthLens** bridges that gap with a fast, interpretable NLP pipeline wrapped in a clean **Flask** interface—giving readers and analysts an instant first-pass credibility check.

---

## ⚡ Key Highlights

- **Instant Verdict:** Paste any news article into the web app and get a classification in seconds.
- **Lightweight & Interpretable:** Combines **TF-IDF** feature extraction with **Logistic Regression**—no heavy GPU required.
- **End-to-End Workflow:** Includes modular scripts for text preprocessing, model training, artifact serialization, and web serving.
- **60% Faster Triage:** Designed to streamline simulated fact-checking workflows without sacrificing clarity.

---

## 🧠 Under the Hood

| Stage | Technology / Metric | Role |
| :--- | :--- | :--- |
| **1. Preprocessing** | `preprocess.py` | Cleans, tokenizes, and normalizes raw article text |
| **2. Feature Extraction** | **TF-IDF Vectorizer** | Converts text into weighted term-frequency vectors |
| **3. Classification** | **Logistic Regression** | Predicts **Fake** vs. **Legitimate** news |
| **4. Performance** | **85% Accuracy** | Evaluated on test data; **60%** faster simulated fact-checking |

---

## 📁 Project Structure

```text
├── models/                     # Saved ML model & vectorizer artifacts
│   ├── fake_news_model.pkl
│   └── tfidf_vectorizer.pkl
├── static/                     # Frontend assets
│   ├── css/                    # Stylesheets
│   └── js/                     # Client-side scripts
├── templates/                  # Flask HTML templates
│   ├── index.html              # Home / article input page
│   └── result.html             # Prediction result page
├── app.py                      # Flask web application entry point
├── model_training.py           # Model training & .pkl serialization script
├── preprocess.py               # Text cleaning & preprocessing utilities
├── requirements.txt            # Project dependencies
└── README.md                   # Project documentation
