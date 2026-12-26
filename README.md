# Customer Churn Analysis and Prediction

An end-to-end data science project that analyses customer churn for a telecom company, predicts which customers are likely to leave, and turns the findings into business recommendations. It was completed as part of the SaiKet Systems Data Science internship program and covers all six tasks of the brief in a single, reproducible notebook.

## Table of Contents

- [Problem](#problem)
- [Dataset](#dataset)
- [Project Tasks](#project-tasks)
- [Key Results](#key-results)
- [Key Findings](#key-findings)
- [Business Recommendations](#business-recommendations)
- [Limitations](#limitations)
- [Getting Started](#getting-started)
- [Tech Stack](#tech-stack)

## Problem

Every customer who cancels costs the company the revenue it would have earned, and winning a replacement usually costs more than keeping the customer. If likely leavers can be spotted early, a retention team can step in with a targeted offer.

Only about one customer in four churns, so accuracy alone is misleading. The project reports **precision, recall, F1-score and ROC-AUC** alongside accuracy, with a focus on **recall**, because a missed churner is a customer the business could have tried to keep.

## Dataset

**IBM Telco Customer Churn** (`WA_Fn-UseC_-Telco-Customer-Churn.csv`), a public sample dataset.

| Property | Value |
|---|---|
| Customers | 7,043 |
| Columns | 21 (demographics, services, contract, billing, and the `Churn` label) |
| Churn rate | 26.5% (1,869 customers) |
| Missing values | 11 blank `TotalCharges` entries (0.16%), all new customers with a tenure of zero |
| Duplicates | None |

The CSV is not stored in this repository. The notebook downloads it automatically if it is missing. You can also download it yourself from the [IBM sample data](https://github.com/IBM/telco-customer-churn-on-icp4d) or [Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn).

## Project Tasks

The notebook `Customer_Churn_Analysis_and_Prediction.ipynb` walks through six tasks step by step, with a plain-English explanation of what each step does and why.

| # | Task | What it does |
|---|---|---|
| 1 | **Data Preparation** | Quality checks, diagnoses and fixes the missing values, encodes categories, scales numbers, makes a stratified 80/20 train-test split and builds a leakage-free preprocessing pipeline. |
| 2 | **Exploratory Data Analysis** | Overall churn rate, demographics (gender, partner, dependents, seniors), tenure, contract type, payment method, service add-ons and correlations. |
| 3 | **Customer Segmentation** | Rule-based segments by tenure, monthly charges and contract; K-Means clustering; ranks high-value customers at risk by expected revenue loss. |
| 4 | **Churn Prediction Model** | Four algorithms (Logistic Regression, Decision Tree, Random Forest, Gradient Boosting), 10 engineered features, feature selection, 5-fold cross-validation, `GridSearchCV` tuning and decision-threshold tuning. |
| 5 | **Model Evaluation and Interpretation** | Test-set scores, confusion matrices, ROC curves and AUC, precision-recall curve, permutation importance, Random Forest importance and logistic coefficients. |
| 6 | **Business Recommendations** | Risk tiers, campaign impact scenarios, sensitivity analysis, a prioritised customer list and six evidence-based recommendations. |

**Fair-testing rules:** the same stratified split is used throughout (`random_state=42`), and everything learned from data (imputation values, scaling, encoding, tuned settings, the decision threshold and the choice of final model) comes from the training set only. The final model was chosen by cross-validation on training data, not by test score.

**Automatic outputs:** every chart is saved as a PNG the moment it is drawn, key tables are saved as CSV, and the last cell zips everything (and downloads it automatically in Google Colab). A full run produces 22 charts and 16 tables.

## Key Results

The final model is **Gradient Boosting**, trained on 29 features (10 engineered) and evaluated on 1,409 unseen test customers.

| Metric | Before: best default model, 5 features | Final @ 0.50 cut-off | Final @ 0.35 cut-off |
|---|---|---|---|
| Accuracy | 0.791 | **0.801** | 0.784 |
| Precision | 0.630 | **0.663** | 0.574 |
| Recall | 0.519 | 0.511 | **0.717** |
| F1-score | 0.569 | 0.577 | **0.637** |
| ROC-AUC | 0.830 | **0.844** | **0.844** |

How to read this:

- **Standard setting (0.50):** slightly more accurate and more precise than the baseline, and better at ranking risky customers (ROC-AUC 0.830 to 0.844).
- **Retention setting (0.35):** the model flags more customers. It catches **268 of 374 churners (72%)** versus 194 (52%) before, at the cost of more false alarms (199 versus 114). Overall accuracy is slightly lower.
- Which setting to use is a business decision that depends on the cost of an unnecessary offer versus the cost of losing a customer.
- All four tuned models perform similarly (test ROC-AUC 0.831 to 0.844). The improvement comes mostly from using more of the customer data and from tuning the threshold, rather than from the choice of algorithm. The ROC-AUC gain is real but modest.

> Exact numbers can shift slightly between runs and library versions, for example in which gradient boosting settings the grid search selects.

## Key Findings

These are associations in the data, not proven causes.

| Factor | Group | Churn rate |
|---|---|---|
| Contract | Month-to-month / One year / Two year | 42.7% / 11.3% / 2.8% |
| Payment method | Electronic check / other methods | 45.3% / 15-19% |
| Tenure | 0-12 months / 49-72 months | 47.4% / 9.5% |
| Internet service | Fiber optic / DSL / none | about 42% / 19% / 7% |
| Add-ons | Without online security or tech support / with | about 42% / 15% |
| Gender | Female / Male | 26.9% / 26.2% (no real difference) |

- Churners leave **early**: median tenure is 10 months for churners versus 38 for customers who stay, and they pay more per month (median $79.65 versus $64.43).
- The riskiest, most valuable group is **high-bill, month-to-month customers in their first year**: about 75% churn, and the largest expected monthly revenue loss.
- The model relies mainly on **tenure** and **contract type**, followed by the engineered fiber-plus-month-to-month flag, online security and tech support, which matches the exploratory analysis.

## Business Recommendations

| # | Recommendation | Evidence |
|---|---|---|
| 1 | Move month-to-month customers to longer contracts with a modest first-year discount or perk | Churn is 42.7% month-to-month versus 2.8-11.3% on longer contracts |
| 2 | Run a first-12-months onboarding programme (welcome call, check-ins at months 3 and 6) | 47.4% of first-year customers churn |
| 3 | Offer tech support and online security as a free trial or low-cost bundle | About 42% churn without them versus 15% with them |
| 4 | Review fiber-optic pricing and service quality | Fiber churn is about 42% versus 19% for DSL |
| 5 | Encourage auto-pay with a small bill credit for electronic-check payers | Electronic check churn is 45.3% versus 15-19% for other methods |
| 6 | Operationalise the model: score customers monthly, contact high and medium risk tiers, retrain regularly | The High risk tier churns almost six times as often as the Low tier |

**Estimated impact (illustrative):** in a scenario with a 30% offer acceptance rate, a 15% discount for 12 months and a $2 contact cost, contacting only model-flagged customers gives the best net benefit (about $53,000 on the 1,409 test customers, with the expected churn rate falling from 26.5% to about 20.8%). That beats contacting everyone (about $46,000). The result stayed positive across all tested acceptance rates (10-50%) and discounts (5-25%). These inputs are assumptions and should be replaced with real company figures.

## Limitations

- **Correlation is not causation.** Test any retention action on a small group with a control group first.
- **Still misses churners.** In the retention setting, 106 of 374 churners were not flagged.
- **False alarms cost money.** Flagging more customers means contacting some who would have stayed.
- **Limited information.** The data has no complaints, outages, competitor offers or usage data.
- **Single split.** Results come from one 80/20 split of 1,409 test customers, so small differences between models are within normal noise.
- **Illustrative business numbers.** The revenue estimates rest on assumed rates, discounts and costs.
- **Snapshot data.** Customer behaviour changes, so the model needs monitoring and periodic retraining, and its use should be checked for unfair treatment of any customer group.

## Getting Started

### Run in Google Colab

1. Open `Customer_Churn_Analysis_and_Prediction.ipynb` in Colab (upload it, or open it from GitHub).
2. Run all cells. If the dataset is not found, the notebook downloads it, or asks you to upload it as a last resort.
3. At the end, the zip of all charts and tables downloads automatically.

### Run locally

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
jupyter notebook
```

Open the notebook and run all cells. Charts and tables are saved to a `churn_project_outputs` folder next to the notebook, and a zip of them is created at the end. A full run takes about a minute on a laptop and can take a few minutes on Colab's free CPU because of the grid searches.

## Tech Stack

Python, pandas, NumPy, scikit-learn (pipelines, `GridSearchCV`, `HistGradientBoostingClassifier`, K-Means, permutation importance), matplotlib, seaborn, Jupyter / Google Colab.
