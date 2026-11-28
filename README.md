# Predictive Maintenance – Failure Classification

## Project Overview

This project aims to identify equipment failures using machine
learning algorithms and evaluate the impact of SMOTE on highly
imbalanced datasets.

## Dataset

- Total records: 124,494
- Unique devices: 1,168
- Failure records: 106
- Failure rate: 0.085%
- Target variable: failure (0 = Normal, 1 = Failure)

## Technologies

- Python
- Pandas
- Scikit-learn
- Imbalanced-learn (SMOTE)
- XGBoost
- Google Colab

## Project Workflow

1. Data Understanding
2. Exploratory Data Analysis (EDA)
3. Data Preprocessing
4. Chronological Train and Test Split
5. Feature Scaling with StandardScaler
6. Handling Imbalanced Data with SMOTE
7. Classification Model Training
8. Model Evaluation and Comparison

## Model Performance

| Model | SMOTE | Accuracy | Precision | Recall | F1-Score |
|---|---|---:|---:|---:|---:|
| Logistic Regression | No | 99.89% | 0% | 0% | 0.000 |
| Logistic Regression | Yes | 95.82% | 1.15% | 52.17% | 0.023 |
| Random Forest | No | 99.89% | 0% | 0% | 0.000 |
| Random Forest | Yes | 99.04% | 1.35% | 13.04% | 0.024 |
| XGBoost | No | 99.87% | 9.09% | 4.35% | 0.059 |
| XGBoost | Yes | 99.14% | 1.52% | 13.04% | 0.027 |

## Key Findings

- SMOTE improved failure recall across all three algorithms.
- Logistic Regression with SMOTE achieved the highest recall
  of 52.17%, detecting 12 out of 23 actual failures.
- SMOTE also increased the number of false alarms.
- Accuracy alone is not a reliable evaluation metric for
  highly imbalanced datasets.

## Conclusion

Logistic Regression with SMOTE demonstrated the best failure
detection performance in terms of recall.

However, further improvements and validation are required to
reduce false alarms and establish reliable advance failure
prediction before real-world deployment.

## About

This project was developed as part of my Artificial
Intelligence and Machine Learning education.
