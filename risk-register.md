# Risk Register — Customer Churn ML

| ID | Risk | Likelihood | Impact | Mitigation / control | Owner |
|---|---|---|---|---|---|
| R1 | Very small training sample causes unstable estimates | High | High | Collect substantially more representative data and use proper validation | ML/Data team |
| R2 | Plan type perfectly separates the target in the sample | High | High | Test on independent data and compare with/without `plan_type` | ML/Data team |
| R3 | Feature leakage from information observed after the prediction point | Medium | High | Define prediction timestamp and verify feature availability | Data/ML team |
| R4 | False negative misses a customer who later churns | Medium | High | Track churn recall and review important false negatives | Customer Success |
| R5 | False positive causes unnecessary retention action | Medium | Medium | Tune threshold against intervention capacity and monitor precision | Customer Success |
| R6 | Customer data is exposed publicly | Medium | High | Do not publish real sensitive customer data; restrict repository access if required | Project owner |
| R7 | Model is used for punitive or unrelated decisions | Low/Medium | High | Document intended use and prohibit unrelated decisions | Business owner |
| R8 | Model performance degrades over time | Medium | High | Monitor drift, performance, and retrain when justified | ML/Data team |
| R9 | Protected-group fairness cannot be assessed | High | High | Obtain appropriate governance-approved group information for fairness testing where lawful and necessary | Responsible AI owner |
| R10 | Automated output is treated as certain | Medium | High | Present probabilities/risk flags as decision support and retain human review | Business owner |

## Human-review and rollback conditions

### Human review
A human reviewer should be involved when:
- the intervention is consequential;
- the model confidence is uncertain;
- the customer has unusual circumstances;
- the model conflicts with important business context.

### Rollback / disable conditions
Pause or roll back the model if:
- validation performance drops materially below the approved baseline;
- leakage or data-quality issues are discovered;
- false-negative rates become unacceptable;
- unexpected segment disparities appear;
- input data definitions change without revalidation.

## Monitoring
At minimum monitor:
- missingness;
- feature distributions;
- class distribution;
- churn precision and recall;
- false-positive and false-negative rates;
- calibration;
- segment-level error patterns.
