## Binning
We also tried binning after making the models, having low risk (<5%), mid risk (<15%), & high risk (>15%). 

Model | Risk < 5% | 5% < Risk < 15% | Risk > 15%
-- | -- | -- | --
Logistic Regression (% of actual defaults in each) | 3.0% | 8.8% | 22.3%
Gradient Boosting | 2.7% | 8.5% | 22.6%

This is a bit better than just assigning default or not, but it still has issues. For one, a large percent of people who do not default end up in the high risk bin, and would probably be charged a higher rate. Also, there is a decent percent of people who actually do default but end up in the lowest risk bin. There is also the concern about gender. A male could end up in the highest risk bin just for being male, even if he doesn't default.


## Gender
Gender, age and marital status cannot legally be used in real US lending decisions, but we saw a correlation & decided to use it even though it's highly unethical. It is fine for a class project, and we would drop it for real use.

## How to improve
If I had more time, I would try a lot more hyper parameters for the GBM. We would also remove gender, since we can't really do that in the workforce, and I think having more bins would help. Probably no more than 5, because while the bins help, I don't think 3 is enough, and having 4-5 I think will show more defined groups based on risk, and we could use that to assign the interest rates. We would use the GBM over the logistic regression model because while it takes more effort to get the hyper parameters right, it has better results. 


