# Fraud Detection with Machine Learning

**Intern:** Salamatu Adams
**Track:** Data Analytics
**Task:** Level 2, Task 3: Fraud Detection
**Internship:** Oasis Infobyte (OIBSIP)

## Project Overview
This project builds a machine learning pipeline to detect fraudulent credit card transactions from a heavily imbalanced dataset. Fraud is only about 0.17% of the data, so handling class imbalance and choosing the right evaluation metrics are the core challenges.

## Dataset
Credit Card Fraud Detection (ULB Machine Learning Group), Kaggle: https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud

It has 284,807 transactions, of which 492 are fraud. The features V1 to V28 are anonymised, alongside Time, Amount and the Class label (1 = fraud). The file is too large to store in this repository, so download it from the link above and place `creditcard.csv` next to the notebook.

## Tools Used
Python, pandas, NumPy, scikit-learn, imbalanced-learn (SMOTE), matplotlib, seaborn, Jupyter Notebook

## What the Notebook Covers
- Class imbalance analysis (fraud is 0.173% of transactions)
- EDA: transaction amounts for fraud vs normal, and fraud by hour of day
- Why accuracy is misleading for imbalanced data
- Stratified 80/20 train/test split
- SMOTE oversampling, applied to the training set only
- Logistic Regression and Random Forest models
- Evaluation with precision, recall, F1-score, confusion matrices and AUC-ROC
- Which metric matters most for fraud detection
- Feature importance and coefficient analysis
- Scalability discussion for 1 million transactions per hour

## Results (fraud class, test set of 56,962 transactions with 98 fraud cases)
| Metric | Logistic Regression | Random Forest |
|---|---|---|
| Recall | 91.8% (90 of 98 caught) | 86.7% (85 of 98 caught) |
| Precision | 5.6% | 40.9% |
| F1-score | about 0.11 | about 0.56 |
| False alarms | 1,519 | 123 |
| AUC-ROC | 0.970 | 0.978 |

## Key Insights
- Accuracy is misleading: predicting "not fraud" for everything would score about 99.83% and catch no fraud.
- Random Forest gives the better balance, with a slightly lower recall than Logistic Regression but more than 90% fewer false alarms.
- The typical fraud amount is small (median $9.25 vs $22.00 for normal transactions), although a group of larger frauds raises the average.
- V14, V10, V12, V17, V16 and V4 appear among the strongest features in both models.
