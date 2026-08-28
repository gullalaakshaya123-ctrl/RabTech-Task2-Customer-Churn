# ML Problem-Framing Memo — Customer Churn

## 1. Decision
The business decision is whether a customer should be flagged for a **churn-retention intervention** based on information available before the intervention decision.

Examples of interventions include a retention message, support follow-up, plan review, or other customer-success action.

## 2. Prediction target
- **Target:** `churned`
- `1` = customer churned
- `0` = customer did not churn

## 3. Unit of observation
One row represents **one customer** identified by `customer_id`.

`customer_id` is an identifier and is excluded from model features.

## 4. Action window
For this internship exercise, the action window is defined as:

> Use the available customer information to identify customers who may be at risk of churn early enough for a retention action.

The supplied dataset does not specify an exact number of days between prediction and intervention, so the precise production action window must be agreed with the business before deployment.

## 5. Available predictors
- `tenure_months`
- `support_tickets`
- `monthly_spend_inr`
- `last_login_days`
- `plan_type`

## 6. Non-ML baseline
A simple non-ML baseline is the **majority-class rule**:
- predict `0` (not churned) for every customer because class `0` is the majority in this dataset.

This baseline is important because a trained model should demonstrate useful performance beyond a trivial rule.

## 7. Success measures
Because missing a real churner can cause a missed retention opportunity, **recall for the churn class** should be monitored. Precision is also important because unnecessary interventions consume business resources.

Primary measures:
- Churn recall
- Churn precision
- F1-score
- Confusion matrix
- Accuracy as a secondary measure
- Probability calibration when predicted probabilities are used

## 8. False-positive and false-negative costs
### False positive
A customer is predicted as likely to churn but does not churn.
- Possible cost: unnecessary retention communication, discounts, or staff time.
- Mitigation: use an intervention threshold that balances recall and intervention capacity.

### False negative
A customer is predicted as not likely to churn but actually churns.
- Possible cost: missed opportunity to retain the customer.
- Mitigation: prioritize recall, monitor false negatives, and provide human review for high-value customers where appropriate.

The supplied materials do not provide monetary cost values, so no numerical cost ratio is assumed.

## 9. Responsible-use boundaries
The model should support customer-success decisions, not automatically make irreversible decisions about customers. It should not be used to deny service, penalize customers, or make decisions unrelated to churn without additional validation and authorization.

## 10. Key limitation
The supplied training dataset contains only **12 rows**. Therefore, any model performance observed in this exercise is highly unstable and should be treated as a demonstration of the workflow rather than evidence that the model is production-ready.
