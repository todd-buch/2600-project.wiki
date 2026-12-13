## Logistic Regression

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