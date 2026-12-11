We used a similar strategy to the lab to train our GBM. We used 75% train and tried a few variations of hyper parameters. 

The grid search kept the learning rate, depth, and subsample fixed and only tried two choices each for the number of trees (100 or 200) and the minimum rows per leaf (50 or 200).

| Trees | Minimum rows per leaf | Mean CV AUC |
| --- | --- | --- |
| 100 | 50 | 0.742 |
| 100 | 200 | 0.742 |
| 200 | 50 | 0.744 |
| 200 | 200 | 0.744 |

The saved model is the last row. 200 trees, at least 200 rows per leaf, learning rate 0.1, depth 3, subsample 0.8, and random_state 4721. On the same test split (76,877 applicants, 6,206 defaults) it has a test MSE of 0.0688 and a test AUC of 0.743.

We decided to change the cutoff from the original 0.5 down to 0.15. This dropped the overall accuracy, but it balanced out the false positive/negative rate more. Before, the false positive rate was basically 0 and the false negative rate was 99.9%. At a cutoff of 0.15 though, the false positive rate is 11.5% and the false negative rate is 61.7%.

|  | Predicted default | Predicted repayment |
| --- | --- | --- |
| Actual default | 2,379 | 3,827 |
| Actual repayment | 8,143 | 62,528 |

Of the 70,671 people who repaid, 8,143 are flagged (false positive rate 11.5%). Of the 6,206 who defaulted, 3,827 are missed (false negative rate 61.7%). Among the 10,522 people the model flags, 22.6% actually defaulted, compared with an 8.1% default rate in the test split.