# Responsible Data Card

## Dataset purpose
The dataset may support a customer-churn risk analysis in which the model helps identify customers who may benefit from a retention intervention.

The model **must not** be used to:
- deny or restrict services;
- penalize customers;
- make unrelated eligibility or employment decisions;
- make irreversible decisions without appropriate human/business review.

## Provenance and permission
The dataset was supplied through the RabTech Academy internship task as **Customer Churn Training Data**.

The supplied task materials do not specify the original data-generation process, individual consent records, licensing terms, or a public source. Therefore:
- provenance beyond the internship-provided file is **not established**;
- consent/licensing status is **not specified** in the supplied materials;
- the dataset should be used only for the intended internship/learning purpose unless the data owner provides further permission.

## Population and representation
The file contains **12 customer records**.

Observed plan groups:
- Basic: 5 records
- Standard: 4 records
- Pro: 3 records

Churn distribution:
- Not churned (`0`): 7 records (58.3%)
- Churned (`1`): 5 records (41.7%)

The dataset is extremely small, so it cannot establish that these proportions represent a broader customer population. No protected demographic attributes are provided, and therefore protected-group representation and fairness cannot be fully evaluated.

A notable sample pattern is that all Basic-plan records are labeled churned while all Pro and Standard records are labeled not churned. This perfect separation may be a small-sample artifact and should not be assumed to hold in a real population.

## Features and target

| Feature | Meaning | Role | Risk / note |
|---|---|---|---|
| `customer_id` | Customer identifier | Identifier only | Excluded from modeling; may create memorization/leakage risk |
| `tenure_months` | Customer tenure in months | Predictor | Validate that value is available at prediction time |
| `support_tickets` | Number of support tickets | Predictor | Could reflect service issues; interpret carefully |
| `monthly_spend_inr` | Monthly customer spend in INR | Predictor | May correlate with customer value; avoid using it to unfairly restrict service |
| `last_login_days` | Days since last login | Predictor | Validate timestamp definition and availability before prediction |
| `plan_type` | Customer plan category | Predictor | Perfectly separates classes in this tiny sample; requires careful validation |
| `churned` | Churn outcome | Target | Label; must not be available as an input feature |

### Leakage considerations
Potential leakage must be checked by confirming that every predictor is known **before** the churn prediction and intervention window.

In particular:
- `churned` must never be used as an input;
- post-churn activity must not be included in `last_login_days` or other features;
- features created after the decision point must be excluded.

No definitive leakage is proven by the supplied file alone; production timestamps and feature-generation logic are required to verify this.

### Sensitive proxies
The supplied dataset contains no explicitly identified protected demographic attributes. However, business variables can sometimes act as indirect proxies for protected characteristics. This cannot be assessed reliably from the supplied 12-row dataset.

## Quality checks
Checks performed on the supplied file:
- Rows: **12**
- Columns: **7**
- Missing values: **0**
- Duplicate rows: **0**
- Duplicate `customer_id` values: **0**
- Churn labels: **7 zeros / 5 ones**
- Numeric IQR outlier check: no outliers detected by the 1.5×IQR rule in the supplied sample
- Categorical `plan_type`: Basic, Standard, Pro
- Train/test separation: performed in the notebook using a stratified hold-out split with `random_state=42`

The dataset is too small for a reliable production validation study.

## Risks and safeguards

| Risk | Potential impact | Safeguard |
|---|---|---|
| Small sample size | Unstable model performance | Treat results as a learning exercise; validate on a much larger dataset |
| Sample imbalance | Minority-class errors may be missed | Report class-specific precision/recall and confusion matrix |
| Perfect plan-type separation | Overfitting / spurious relationship | Validate on new data; inspect performance without `plan_type` |
| Data leakage | Inflated evaluation performance | Enforce feature availability timestamps |
| False positives | Unnecessary interventions/cost | Tune threshold and monitor precision |
| False negatives | Missed retention opportunities | Monitor churn recall and review high-impact errors |
| Privacy | Customer information could be exposed | Limit access, avoid publishing sensitive real customer data |
| Misuse | Model could be used for punitive decisions | Restrict use to retention-support decisions |
| Drift | Future customer behavior may differ | Monitor feature distributions and performance over time |
| Automation risk | Model output may be treated as fact | Keep human/business review for consequential actions |

## Intended evaluation

### Baseline
Majority-class `DummyClassifier` is used as the non-ML baseline.

### Model demonstration
A simple logistic-regression pipeline is included as a transparent baseline ML model, with:
- numeric standardization;
- one-hot encoding for `plan_type`;
- stratified train/test split;
- fixed random seed (`42`).

### Performance
Report:
- accuracy;
- precision for churn;
- recall for churn;
- F1-score;
- confusion matrix.

### Calibration
If predicted probabilities are used for ranking customers by risk, calibration should be assessed with a Brier score and/or calibration curve on a sufficiently large validation dataset.

### Fairness
The supplied dataset has no protected-group labels, so protected-group fairness cannot be established. `plan_type` should be checked for business and fairness implications before production use.

### Error analysis
Review false positives and false negatives and inspect whether errors concentrate by plan type or other meaningful customer segments.

## Release decision
**Not production-ready.** The dataset has only 12 rows and therefore cannot support a reliable deployment decision. The notebook is intended to demonstrate a responsible ML workflow for the internship task.
