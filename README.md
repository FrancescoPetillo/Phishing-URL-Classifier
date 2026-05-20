# Phishing URL Classifier

A machine learning project focused on detecting phishing URLs using supervised learning techniques and cybersecurity-oriented feature analysis.

This project was developed for the course *Artificial Intelligence for Cybersecurity* and explores how machine learning models can identify malicious URLs based on structural and behavioral indicators commonly associated with phishing attacks.

N.B. Il READ.ME del progetto è in inglese per standardizzazione.

---

<img width="1526" height="641" alt="image" src="https://github.com/user-attachments/assets/fed1ab74-3556-4053-ad6a-b804667ea813" />


# Project Overview

Phishing attacks are one of the most widespread cyber threats used to steal credentials, financial information and sensitive user data.

Malicious URLs often:
- imitate legitimate domains
- use suspicious redirections
- abuse HTTPS trust indicators
- contain obfuscated or misleading structures

The goal of this project is to classify URLs as:
- legitimate
- phishing

using machine learning techniques trained on real phishing datasets.

---

# Dataset

The project uses the **Website Phishing Dataset** from the UCI Machine Learning Repository.

Dataset characteristics:
- supervised binary classification
- cybersecurity-oriented engineered features
- discrete values ideal for tree-based models
- realistic phishing indicators

Examples of features:
- URL length
- HTTPS usage
- IP address usage
- redirect behavior
- iframe presence
- abnormal URL structure

---

# Machine Learning Models

Two different models were implemented and compared:

## Decision Tree
- baseline classification model
- interpretable decision logic

## Random Forest
- ensemble learning approach
- improved robustness and accuracy
- better generalization performance

---

# Techniques Used

## Data Preprocessing
- dataset loading
- feature selection
- train/test split

---

## Model Evaluation
- classification report
- confusion matrix
- ROC AUC analysis
- threshold tuning
- cross-validation

---

## Feature Importance Analysis
Analysis of the most relevant phishing indicators influencing model predictions.

---

# Technologies Used

## Machine Learning
- scikit-learn
- pandas
- numpy

## Visualization
- matplotlib
- seaborn

## Development
- Python
- Jupyter Notebook

---

# Repository Structure

```text
phishing-url-classifier/
│
├── dataset/
│   └── uci-ml-phishing-dataset.csv
│
├── docs/
│
├── models/
│
├── notebooks/
│   └── UrlPhishing.ipynb
│
├── screenshots/
│   ├── presentation.pdf
│   └── presentation.pptx
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

# Project Workflow

```text
Dataset
   ↓
Preprocessing
   ↓
Feature Engineering
   ↓
Train/Test Split
   ↓
Decision Tree
   ↓
Random Forest
   ↓
Model Evaluation
   ↓
ROC AUC Analysis
   ↓
Feature Importance
```

---

# Cybersecurity Context

This project demonstrates how machine learning can support:
- phishing detection
- malicious URL classification
- threat analysis
- cybersecurity automation

The focus is not only on prediction accuracy, but also on understanding which URL characteristics are most commonly associated with phishing behavior.

---

# Educational Purpose

This project was developed for:
- cybersecurity learning
- machine learning practice
- phishing analysis
- AI applied to cybersecurity
- supervised classification experimentation

---

# Future Improvements

Possible future extensions:
- deep learning models
- live URL scanning API
- browser extension integration
- real-time phishing detection
- web interface deployment
- model export and inference pipeline
