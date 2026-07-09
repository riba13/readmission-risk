# 🏥 Hospital Readmission Risk Prediction

Predicting 30-day hospital readmission risk for diabetic patients using real clinical data and machine learning.

---

## Overview

Hospital readmissions within 30 days of discharge are a major quality-of-care indicator and a significant cost driver. This project builds and evaluates a binary classifier to identify patients at elevated risk of early readmission, using the publicly available **Diabetes 130-US Hospitals dataset** (1999–2008).

**Key question:** Can we predict, at the point of discharge, whether a diabetic patient will be readmitted within 30 days — using only information available in their hospital record?

---

## Dataset

- **Source:** [Kaggle — Diabetes 130-US Hospitals](https://www.kaggle.com/datasets/brandao/diabetes)
- **Size:** ~100,000 hospital encounters across 130 US hospitals
- **Features:** Patient demographics, admission details, lab results, medications, diagnoses
- **Target:** `readmitted` — whether the patient was readmitted in `<30` days, `>30` days, or `NO`

The target is converted to a binary label: `1` = readmitted within 30 days, `0` = otherwise.

---

## Approach

1. **Exploratory Data Analysis** — understanding distributions, missing values, class imbalance
2. **Data Cleaning** — handling `?` encoded missing values, feature selection
3. **Feature Engineering** — encoding categorical variables, selecting clinically meaningful features
4. **Modelling** — Logistic Regression and Random Forest, both with class balancing
5. **Evaluation** — ROC-AUC, precision/recall, confusion matrix, feature importances
6. **Reflection** — honest discussion of limitations and next steps

---

## Results

| Model | ROC-AUC |
|---|---|
| Logistic Regression | 0.633 |
| Random Forest | 0.597 |

---

## Key Findings

Top features: num_lab_procedures, num_medications, time_in_hospital.
Sicker patients get more tests, more medications, and stay longer. 

Logistic Regression outperformed Random Forest. This often happens when the dataset has class imbalance and limited informative features.

---

## Limitations

- Class imbalance: only ~11% of encounters result in <30-day readmission
- LabelEncoder applied to ordinal and nominal features without distinction — a more careful encoding would improve results
- Medication columns (24 features) excluded for simplicity — including them may improve recall
- No temporal validation: the dataset spans 1999–2008 and clinical practice has changed significantly
- The model predicts correlation, not causation — it cannot tell us *why* a patient is at risk

---
