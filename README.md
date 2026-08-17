# Telecom Credit Scoring

## Project Overview

This project was carried out as part of the **Machine Learning 1 practical coursework** at the **Sub-regional Institute of Statistics and Applied Economics (ISSEA)** during the 2025–2026 academic year.

The objective is to develop a binary classification model capable of predicting whether a customer is a **good payer** or a **bad payer** in a telecom micro-credit service.

A good payer is defined as a customer who fully repays their debt no later than one month after the due date.

The project combines statistical modeling and machine learning techniques to analyze repayment behavior and develop a predictive credit scoring model.

## Objectives

The main objectives of this project are to:

- Clean and preprocess the customer dataset;
- Handle duplicates, missing values, logical inconsistencies and outliers;
- Perform exploratory and descriptive data analysis;
- Identify variables associated with repayment behavior;
- Develop a Logistic Regression model;
- Develop a Gradient Boosting model;
- Evaluate and compare model performance;
- Identify the main factors associated with repayment behavior.

## Dataset

The dataset contains information about customers who subscribed to a telecom micro-credit service.

The variables cover several dimensions:

- **Telecom variables:** customer tenure, data usage, voice usage and average spending;
- **Mobile Money variables:** transaction activity and Mobile Money revenues;
- **Socio-demographic variables:** customer age;
- **Repayment variables:** total amount repaid, number of payments and repayment history.

The target variable is:

`is_good_payer`

- `1` = good payer
- `0` = bad payer

After preprocessing, the final dataset contains **22,682 observations and 26 explanatory variables**.

> **Data privacy:** The original customer-level dataset is not included in this repository because it was provided for academic purposes and may contain sensitive information.

## Data Preprocessing

The preprocessing pipeline includes:

1. Removal of duplicate observations;
2. Detection and treatment of logically impossible values;
3. Exclusion of observations with age below 18;
4. Correction of inconsistencies between Mobile Money tenure and total customer tenure;
5. Analysis of the missing-data mechanism;
6. Creation of missing-value indicators;
7. Median imputation for age;
8. Zero imputation for selected Mobile Money variables;
9. Median imputation for selected telecom variables;
10. Detection of outliers using the Interquartile Range (IQR);
11. Winsorization of extreme values using the 1st and 99th percentiles.

These steps were designed to preserve useful information while improving the quality and consistency of the data used for modeling.

## Exploratory Data Analysis

The exploratory analysis includes:

- Univariate analysis of categorical and numerical variables;
- Analysis of the target variable;
- Boxplots and histograms;
- Correlation analysis;
- Bivariate analysis between explanatory variables and repayment status.

The final dataset contains approximately **72% good payers and 28% bad payers**.

The analysis also highlights relationships between repayment behavior and variables such as customer tenure, Mobile Money activity, telecom usage and financial capacity.

## Models

### 1. Logistic Regression

Logistic Regression was used as the classical statistical benchmark because of its interpretability and its ability to estimate the probability of being a good payer.

On the reported evaluation, the Logistic Regression model achieved:

- **AUC-ROC:** 0.897
- **F1-score:** 0.93
- **Accuracy:** approximately 83%

### 2. Gradient Boosting

Gradient Boosting was implemented as an ensemble learning approach capable of capturing nonlinear relationships and interactions between variables.

On the test set, the model achieved:

- **Accuracy:** 95.55%
- **Precision:** 94.79%
- **Recall:** 99.23%
- **F1-score:** 96.96%
- **AUC-ROC:** 98.65%

The 5-fold cross-validation produced a mean AUC of **0.9881**, with a standard deviation of **0.0020**, indicating stable performance across folds.

## Model Comparison

| Metric | Logistic Regression | Gradient Boosting |
|---|---:|---:|
| AUC-ROC | 0.897 | **0.9865** |
| F1-score | 0.93 | **0.9696** |
| Accuracy | ~83% | **95.55%** |
| Recall | Not specified | **99.23%** |
| Interpretability | High | Medium |

The results show that **Gradient Boosting clearly outperformed Logistic Regression** on the main predictive performance metrics.

The most important variables identified by the Gradient Boosting model were:

1. `actual_monthly_purchase_power` — 33.32%
2. `forcast_monthly_purchase_power` — 17.63%
3. `payment_frequency` — 12.47%
4. `total_paid` — 11.68%
5. `regular_payer` — 6.77%

These results suggest that **financial capacity and repayment behavior** are major drivers of credit repayment prediction.

## Repository Structure

```text
telecom-credit-scoring/
│
├── README.md
│
├── NOTEBOOK_FINAL.ipynb
│
├── Credit_Scoring_Report.pdf
│   
│
├── README.md
│   
│
├── requirements.txt
│
└── .gitignore
```

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Authors

**Group 1 — ISSEA**

- EWOUNDJO Christian
- ANGO Paterno
- MANAMBIRAVAKA Anaelle
- NGAMI Garcia

**Academic year:** 2025–2026

## Academic Context

This project was developed as part of the **Machine Learning 1 practical coursework** at the **Institut Sous-régional de Statistique et d'Économie Appliquée (ISSEA)**.

The study focuses on the application of machine learning techniques to credit scoring in the context of telecom micro-finance services.

## Report

The complete academic report is available in the `report/` directory.

## Disclaimer

This repository is intended for **academic and educational purposes**. The models presented here should not be used directly for real-world credit decisions without additional validation, monitoring, fairness assessment and regulatory compliance.
