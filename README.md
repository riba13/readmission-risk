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

Top features: num_lab_procedures, num_medications, time_in_hospital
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

## Project Structure

```
readmission_project/
│
├── data/
│   └── diabetic_data.csv          ← download from Kaggle (not committed to git)
│
├── notebooks/
│   └── readmission_analysis.ipynb ← main analysis notebook
│
├── outputs/
│   ├── target_distribution.png
│   ├── missing_values.png
│   ├── feature_distributions.png
│   ├── confusion_matrices.png
│   ├── roc_curves.png
│   └── feature_importances.png
│
└── README.md
```

---

## How to Run

```bash
# 1. Clone the repo
git clone https://github.com/YOUR_USERNAME/readmission-risk
cd readmission-risk

# 2. Install dependencies
pip install pandas numpy matplotlib seaborn scikit-learn jupyter

# 3. Download the dataset from Kaggle and place in data/

# 4. Launch the notebook
jupyter notebook notebooks/readmission_analysis.ipynb
```

---

## Possible Next Steps

- Add the 24 medication columns and compare results
- Try XGBoost or a simple neural network
- Use SHAP values to explain individual predictions
- Perform temporal cross-validation (train on earlier years, test on later years)
- Investigate whether the model performs equally well across age groups and admission types

---

## Author

**Bora Demi**  
Senior Software Engineer | Transitioning to Research Software Engineering  
[LinkedIn](https://linkedin.com/in/bora-demi-613b1395)
