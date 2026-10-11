# Data

This project uses the **IBM Telco Customer Churn** dataset (7,043 customers, 21 columns). The CSV is not stored in this repo.

## Get the data

1. Download `WA_Fn-UseC_-Telco-Customer-Churn.csv` from [Kaggle: Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn).
2. Place it in this `data/` folder, or upload it to Databricks before running `notebooks/notebook.ipynb`.

## Columns used

- **Target:** `Churn` (Yes/No)
- **Account:** `tenure`, `Contract`, `PaymentMethod`, `PaperlessBilling`, `MonthlyCharges`, `TotalCharges`
- **Services:** `PhoneService`, `MultipleLines`, `InternetService`, `OnlineSecurity`, `OnlineBackup`, `DeviceProtection`, `TechSupport`, `StreamingTV`, `StreamingMovies`
- **Demographics:** `gender`, `SeniorCitizen`, `Partner`, `Dependents`
- **ID:** `customerID` (not used as a feature)