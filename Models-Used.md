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