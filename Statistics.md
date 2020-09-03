# OpenSmile Statistics

This notebook calculates correlation, cohen's d, chi squared test, ANOVa test and Logistic Regression on the OpenSMILE Data using functions contained in the Helper.py script.

## Correlation and Cohen's d

Cohen's d is calculated using numpy, while correlation is calculated using the pandas `corr()` function. Furthermore both functions print their result.

## Chi squared test

Uses the statsmodels `chi2_contingency()` function. For this it constructs a frequency table using a Helper.py function `calcFrequencyTable()`, which calculates frequencies given the max value of samples.

Furthermore for age a post-hoc analysis is conducted by using statsmodels `multipletests`. It is computed by the Helper.py function `chi2_post_hoc()`.

## ANOVA

Yet to be implemented...

## Logistic Regression

Uses statsmodels `logit()` by calling the Helper function `multiLogReg()` or `logReg()`. `multiLogReg()` calculates a model based on the whole data set, e.g. emotion will be predicted using all emotions, not only one emotion as in `logReg()`.