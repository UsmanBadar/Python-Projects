# Telco Customer Churn Analysis

Who churns, why, and who is likely to churn next. Data prepared and modelled in **Databricks (Python, pandas, scikit-learn)**, presented in a **Power BI** story page.

![Dashboard](images/dashboard.png)

## Key results

- **7,043 customers**, **1,869 churned (26.5%)**, **$139.1K/month** lost revenue (≈ $1.67M/year).
- Three independent churn drivers: **tenure 0–12 months**, **month-to-month contract**, **fiber optic internet**.
- Customers with all three drivers churn at **70.2%**, versus **3.4%** with none (20× difference).
- Model flags **2,372 potential churners** (probability ≥ 0.35); **913** also match all three drivers (priority group).

## Methodology

1. **Data cleaning (Databricks, pandas)**
   - Cast `TotalCharges` to numeric and handled blanks for tenure-0 customers.
   - Standardised Yes/No fields and category labels.

2. **Feature engineering**
   - `TenureGroup`: 0–12, 13–24, 25–48, 49–72 months.
   - `ContractMonths`: month-to-month = 1, one year = 12, two year = 24.
   - `ServiceCount`: number of 6 add-on services (security, backup, device protection, tech support, streaming TV, streaming movies).

3. **RFM-style segmentation** (adapted for subscriptions: tenure, engagement, monetary)
   - **T** = tenure quartile (1–4), **E** = add-on count band (0 / 1–2 / 3–4 / 5–6 → 1–4), **M** = `MonthlyCharges` quartile (1–4).
   - Rules, applied in order: **Loyal Core** (T ≥ 3, E ≥ 3) → **At-Risk High Value** (T ≤ 2, M ≥ 3) → **New Low Value** (T ≤ 2) → **Steady** (rest).

4. **Driver screening (descriptive)**
   - Churn rate calculated for every value of all **17 customer attributes**.
   - Kept values with **lift ≥ 1.5×** the 26.5% average and covering **≥ 5% of customers** → **8 attributes** passed.

5. **Logistic regression (scikit-learn)**
   - Pipeline: one-hot encoding (baselines: DSL, bank transfer) + `StandardScaler` + `LogisticRegression`.
   - Validation: 5-fold cross-validation, **AUC ≈ 0.85**.
   - Compared unweighted and class-balanced models; unweighted model used for probabilities.
   - Threshold **0.35** (sized to assumed retention team capacity): **recall 70%, precision 53%** on the test set.
   - Risk bands: High ≥ 0.35, Medium 0.15–0.35, Low < 0.15.

6. **Driver confirmation (model coefficients)**
   - Coefficients on scaled features show each effect *while holding the others constant*. Positive = raises churn, negative = lowers churn.

   | Feature | Coefficient | Reading |
   |---|---|---|
   | tenure | −1.39 | Strongest: longer tenure protects |
   | ContractMonths | −0.56 | Strong: longer contracts protect |
   | InternetService: Fiber optic (vs DSL) | +0.56 | Strong: raises churn |
   | InternetService: No (vs DSL) | −0.53 | Strong: phone-only rarely churn |
   | OnlineSecurity: Yes | −0.18 | Modest protection |
   | PaymentMethod: Electronic check (vs bank transfer) | +0.15 | Weak once others controlled (warning sign, not a driver) |
   | TechSupport: Yes | −0.12 | Modest protection |
   | gender: Male | −0.03 | No effect |

   - `MonthlyCharges` and `TotalCharges` were excluded from interpretation: `TotalCharges` ≈ tenure × monthly charges (multicollinearity).
   - Result: 8 screened attributes → **3 confirmed drivers**.

7. **Scoring and dashboard (Power BI)**
   - Scored table `telco_churn_scored` (probability, risk band, segment) loaded into Power BI.
   - DAX measures for churn rate, lift, lost revenue and potential churners; field parameter for the "Break down by" slicer.
   - Story page in 5 steps: customer base → churned → revenue lost → why they leave (drivers + combination matrix) → who's next (ML).

## Recommendation

Start with the 913 priority customers. A/B test a free protection add-on trial and an offer to move to a 1-year contract, then measure churn after 3 months.

## Limitations

- Single snapshot: no trends over time or cohort analysis.
- Drivers are associations, not proven causes; the A/B test is the proposed check.

## Repository

```
notebooks/   Databricks notebooks (cleaning, segmentation, model)
powerbi/     telco_churn.pbix
images/      dashboard screenshot
data/        dataset download instructions
```

**Data:** [IBM Telco Customer Churn (Kaggle)](https://www.kaggle.com/datasets/blastchar/telco-customer-churn) · **Author:** Usman Badar