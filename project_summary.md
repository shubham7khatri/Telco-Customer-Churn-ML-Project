
**Problem.** Predict which of 7,043 telecom customers will churn (26.5% did) and recommend actions to reduce it.

**Final model.** Gradient Boosting, trained on 29 features (10 engineered), tuned with 5-fold GridSearchCV, selected by cross-validation on training data only.

| Test set (1,409 unseen customers) | Before: Gradient Boosting, 5 features | Final @ 0.50 threshold | Final @ 0.34 threshold |
|---|---|---|---|
| Accuracy | 0.800 | 0.801 | 0.782 |
| Precision | 0.648 | 0.663 | 0.569 |
| Recall | 0.537 | 0.511 | 0.738 |
| F1-score | 0.588 | 0.577 | 0.643 |
| ROC-AUC | 0.832 | 0.845 | 0.845 |

- At the retention setting the model catches **276 of 374 churners** (74%) versus 201 of 374 (54%) before, at the cost of 209 false alarms (versus 109).
- **Top drivers:** tenure, Contract, FiberMonthly; followed by online security, tech support and payment method.
- **Highest-risk group:** new, high-bill customers on month-to-month contracts.
- **Honest note:** the improvement in ROC-AUC is modest (0.832 to 0.845); most of the gain in recall comes from lowering the threshold, which is a deliberate trade-off between catching churners and false alarms.
