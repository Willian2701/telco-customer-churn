# Telco Customer Churn: from exploration to business decision

Who leaves, when they leave, and whether a retention campaign pays off. Based on the IBM Telco Customer Churn sample dataset (7,043 fictional customers).

## Highlights
- 26.5% of customers churned, representing 30.5% of monthly revenue.
- Churn concentrates in the first year and in month-to-month contracts.
- Logistic regression: ROC-AUC 0.849, PR-AUC 0.645 on the test set.
- A value-based threshold catches 86% of churners.
- Simulated net gain of about 52k vs. 28k when contacting everybody. This relies on **illustrative assumptions** (offer cost 50, 30% success rate, 12 months of revenue retained).

## What is inside
`Churn.ipynb`: data cleaning and leakage control, exploratory analysis, Kaplan-Meier, model comparison, probability calibration, SHAP, Cox model and campaign simulation.

## How to run
```bash
pip install -r requirements.txt
jupyter notebook Churn.ipynb
```
The dataset is downloaded with `kagglehub` from `yeanzc/telco-customer-churn-ibm-dataset`.

## Limitations
Single snapshot of fictional data, no calendar dates, associations are not causes, and hyperparameters were not tuned.

## Author
Willian André
