# Telecom Churn and Retention Ranking

Predicts which of 100,000 telecom customers are likely to leave, then ranks who is worth contacting with a limited budget.

![Predicted churn risk against customer value, used to rank retention targets](outputs/figures/17_priority_scatter.png)

A churn score alone does not tell a retention team whom to call. This notebook project joins the score to customer value and campaign cost, and keeps what the data shows apart from what the business case assumes.

## Results

20,000 held-out customers; final model is a weighted blend of LightGBM and CatBoost.

| Metric | Value | How to read it |
|---|---:|---|
| ROC-AUC | 0.696 | Moderate ranking ability |
| PR-AUC | 0.685 | Random guessing would score about 0.496 |
| Lift in the top 10% | 1.59× | The highest-risk tenth leaves 1.59 times as often as average |
| Recall / precision at the chosen threshold | 91.0% / 55.5% | The threshold flags about 81% of customers, so use the ranking, not the yes/no label |

LightGBM, XGBoost and CatBoost were almost level on PR-AUC (0.681 to 0.682), ahead of random forest (0.657) and logistic regression (0.625). Fifty rounds of tuning added little.

**Strongest signal: device age.** Churn rises from 41.7% for devices under 180 days old to 57.9% past two years. That is an association; the data cannot show that a new phone would keep a customer.

<img src="outputs/figures/03_eda_device_age_churn.png" width="70%" alt="Observed churn rising across four device-age bands">

## From score to decision

```mermaid
flowchart LR
    A[Churn risk] --> D[Expected net value]
    B[Monthly revenue] --> D
    C[Assumed acceptance,<br/>retention period, margin, cost] --> D
    D --> E[Ranked customers]
```

The base scenario contacts 2,000 customers and models $783,707 in net value on a $130,000 campaign. Acceptance rate, retention period and margin are assumptions, so this is a planning figure and not a measured return.

## Method

- **Split:** 64% train, 16% validation, 20% test, stratified, seed 42.
- **Leakage control:** imputation, percentile features and customer segments are fitted on training data only.
- **Features:** 22 added, covering device lifecycle, value, service friction and usage.
- **Selection:** five-fold cross-validation, then Optuna on LightGBM.

## Run it

```bash
python -m pip install -r requirements.txt
jupyter notebook notebooks/YasminWalid.ipynb
```

Results can shift slightly with library versions and hardware.

## Where things are

| Path | Contents |
|---|---|
| [`docs/FULL_ANALYSIS.md`](docs/FULL_ANALYSIS.md) | The complete write-up: data quality, tests, features, tuning, segments and scenarios |
| [`notebooks/`](notebooks/) | The analysis notebook |
| [`outputs/`](outputs/) | Figures, tables and saved models |
| [`docs/`](docs/) | Dataset notes and business-driver report |

## Limits

No calibration check, no live experiment and no causal estimate. The next useful step is a randomized trial, followed by a model of who can be persuaded to stay.
