## Logistic Regression
We chose logistic regression because it is simple and fast, and every weight can be explained, so it works as a baseline to compare against gradient boosting. It gives each feature a weight. A negative weight lowers the risk of default and a positive weight raises it. For one client, the model multiplies each feature by its weight, adds the results together with a starting number (the intercept), and passes the total through the logistic function, 1 / (1 + e^-total), which turns it into a chance of default between 0% and 100%. For example, one test client's total was -1.735, so their chance of default was 1 / (1 + 5.667) = 15%. They did not default.

**Features.** The model uses 10 features, all from `application_train.csv`: `EXT_SOURCE_2`, `EXT_SOURCE_3`, `EXT_SOURCE_3_MISSING` (1 if score 3 was blank), `DAYS_EMPLOYED`, `DAYS_BIRTH`, `ANNUITY_TO_INCOME`, `IS_MALE`, `OWN_CAR`, `REVOLVING_LOAN` (1 for a revolving loan instead of a cash loan), and `HIGHER_EDUCATION` (1 for a college or academic degree). A version with all 23 features from the full feature list scored a test AUC of 0.736, so these 10 keep most of the signal and are much faster to run because they need only one file.

**Preparation.** The data is split 75% train and 25% test with `stratify` and `random_state=4721`, the same split as gradient boosting. Blank values in `EXT_SOURCE_2`, `EXT_SOURCE_3`, and `ANNUITY_TO_INCOME` are filled with the training median, and the numbers are scaled using the training mean and spread only, so nothing from the test set leaks into training. 365243 in `DAYS_EMPLOYED` is changed to 0, and `DAYS_EMPLOYED` and `DAYS_BIRTH` have their signs flipped.

**Hyper parameters.** We used the following, with `C` chosen by a grid search over `[0.001, 0.01, 0.1, 1, 10]` using 3-fold cross-validation on the training split, scored by AUC. All five values scored about the same (0.731), so tuning made almost no difference.
```Python
LogisticRegression(
    C=0.001,
    max_iter=1000,
)
```

**Results.** The test AUC is 0.728. AUC does not depend on the cutoff, but accuracy and the error rates do:

| Cutoff | Accuracy | False positive rate | False negative rate |
| --- | --- | --- | --- |
| 0.5 | 91.92% | 0.027% | 99.74% |
| 0.15 | 85.14% | 10.4% | 65.7% |

At a cutoff of 0.5 the model flags almost nobody, so its accuracy is about the same as always predicting no default (91.93%). At a cutoff of 0.15 the confusion matrix on the 76,877 test clients is:

| | Predicted positive | Predicted negative |
| --- | --- | --- |
| Actual positive | 2130 | 4076 |
| Actual negative | 7347 | 63324 |

**What it learned.** The two outside credit scores are the strongest signals, and a higher score means lower risk. Higher education, older age, owning a car, a revolving loan, and longer employment also lower the risk. A missing `EXT_SOURCE_3`, being male, and a high payment compared to income raise it. When the test clients are sorted into five equal groups by predicted risk, the real default rate rises from 2.2% in the lowest group to 19.1% in the highest, against an 8.1% average.

**Limits.** Logistic regression only learns straight-line effects, so it cannot capture combinations such as a low credit score together with a short job history. Gender, age, and marital status also cannot legally be used in real US lending decisions. We kept gender for this project only.

## Gradient Boosting
We choose GBM because it can be more accurate even though it takes more time & effort to do. We used the following hyper parameters:
```Python
GradientBoostingRegressor(
    learning_rate=0.1,
    n_estimators=200,
    max_depth=3,
    min_samples_leaf=200,
    subsample=0.8,
    random_state=4721,
)
```

## How to compare
Since only 8% of the people in the dataset will actually default, this means we can achieve 92% accuracy in a model by always predicting that they will not default. This makes accuracy alone deceptive. We use AUC instead, which is the area under the ROC curve. Essentially all this does is compare how often the people who actually default were ranked at a higher chance of default by the model, compared to those who did not default. We also use false positive/negative rate to help compare.

## Correlation matrix
Red means the two columns rise together, blue means one rises while the other falls, and the 1.00 diagonal is each column with itself. 
<img width="1388" height="1193" alt="corr_matrix" src="https://github.com/user-attachments/assets/741ac670-6ae0-4e27-bc18-c412fdd7e60a" />

On the gradient-boost training split, after the sign flips and the 365243 employment fix, the columns that actually line up with TARGET are the two external scores, age, schooling, employment, open bureau loans, gender, and earlier refusals. 
CODE_GENDER_M is 1 for male applicants, with female as the dropped baseline. Men default at 10.1% and women at 7.0%, which is a correlation of +0.05. 
The external scores are the only entries past 0.10 in absolute value, both about −0.16, and they only correlate 0.09 with each other, so a high EXT_SOURCE_2 is not a stand-in for a high EXT_SOURCE_3. 
Older applicants default less often: DAYS_BIRTH is already a positive age, and its correlation with default is −0.08. More refused earlier applications go with more default (+0.07), and higher education goes with less (−0.06). 
DAYS_EMPLOYED is about as tied to default as NOT_EMPLOYED and correlates −0.40 with that flag, so the flag stands in for both. 
The 0.62 between DAYS_BIRTH and NOT_EMPLOYED is the pensioner group, who are older and not in a job.