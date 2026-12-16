**Hyper parameters.** We used the following:
```Python
LogisticRegression(
    C=0.001,
    max_iter=1000,
)
```

We used a similar strategy to the lab to train our logistic regression. We used 75% train and tried a few variations of hyper parameters.

The grid search kept the maximum iterations fixed at 1,000 and only tried five choices for C, which controls how strongly the weights are limited (a smaller C limits them more). The scores are the mean AUC from 3-fold cross-validation on the training split.

| C | Mean CV AUC |
| --- | --- |
| 0.001 | 0.731 |
| 0.01 | 0.731 |
| 0.1 | 0.731 |
| 1 | 0.731 |
| 10 | 0.731 |

All five scored the same to three decimals, so tuning made almost no difference. The saved model is the first row, C = 0.001, which scored highest by a tiny margin (0.73140 vs 0.73136). On the same test split (76,877 applicants, 6,206 defaults) it has a test MSE of 0.0695 and a test AUC of 0.728.

We decided to change the cutoff from the original 0.5 down to 0.15, the same as for gradient boosting. This dropped the overall accuracy, but it balanced out the false positive/negative rate more. Before, the false positive rate was basically 0 (0.027%) and the false negative rate was 99.7%. At a cutoff of 0.15 though, the false positive rate is 10.4% and the false negative rate is 65.7%.

|  | Predicted default | Predicted repayment |
| --- | --- | --- |
| Actual default | 2,130 | 4,076 |
| Actual repayment | 7,347 | 63,324 |

Of the 70,671 people who repaid, 7,347 are flagged (false positive rate 10.4%). Of the 6,206 who defaulted, 4,076 are missed (false negative rate 65.7%). Among the 9,477 people the model flags, 22.5% actually defaulted, compared with an 8.1% default rate in the test split. At the same cutoff, gradient boosting misses fewer defaulters (61.7% vs 65.7%) but flags more people who repaid (11.5% vs 10.4%).
