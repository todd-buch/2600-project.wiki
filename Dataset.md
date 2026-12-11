## About the dataset
The data is the Kaggle Home Credit Default Risk set from 2018. It has 307,505 clients with a known outcome in the training file, and about 8% of them defaulted. PII removed. Unsure where the data originated. Link: https://www.kaggle.com/c/home-credit-default-risk


## Features used
Feature | What it is | Weight | Odds ratio | Effect on risk
-- | -- | -- | -- | --
EXT_SOURCE_3 | Outside credit score 3 | -0.520 | 0.595 | Higher score, lower risk
EXT_SOURCE_2 | Outside credit score 2 | -0.432 | 0.649 | Higher score, lower risk
IS_MALE | Client is male | 0.193 | 1.213 | Higher risk*
HIGHER_EDUCATION | College or academic degree | -0.192 | 0.825 | Lower risk
DAYS_BIRTH | Age | -0.169 | 0.845 | Older, lower risk
EXT_SOURCE_3_MISSING | Score 3 was blank | 0.120 | 1.127 | Higher risk
OWN_CAR | Owns a car | -0.119 | 0.888 | Lower risk
REVOLVING_LOAN | Revolving loan instead of a cash loan | -0.114 | 0.892 | Lower risk
DAYS_EMPLOYED | Time employed | -0.112 | 0.894 | Longer, lower risk
ANNUITY_TO_INCOME | Yearly loan payment divided by income | 0.069 | 1.072 | Higher risk




*Using gender in the model would almost certainly be illegal. We expand on this & discuss the ethics of using gender in the model in the discussion section.

## Pre-processing:
- Remove rows that don't have an outcome of default or not 
- Days_employed = 365243 -> 0 for unemployed 
- The few rows with code_gender = "XNA" or name_family_status = "Unknown" are removed
- Rare income types (Unemployed, Student, Businessman, Maternity leave) are collapsed into "Other"
- Some missing values (EXT_SOURCE_2, EXT_SOURCE_3, and ANNUITY_TO_INCOME) are set to the median
- Split: train 75%, test 25%
