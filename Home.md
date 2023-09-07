Welcome to the stockanalytics wiki!

# Descriptive Statistics

## Mean

* Default R script: `mean(x)`

## Median

* Default R script: `median(x)` or `quantile(x, 0.5)`

## Mode

Rarely used in Finance, but can be referred as the 'height' of distribution, representing the most frequent observation value.  

* Default R script: `mode(x)` 

## Standard Deviation

* Default R script: `sd()`
* Advanced R script: `apply(x,2, function(col) sd(col))`

## Skewness

Comparing to previous statistical measures, skewness can be applied to only one set at the time. However, this functional limitation is possible to overcome without any libraries using `apply()`. Otherwise, try timeSeries library with `colSkewness()`.

* Default R script: `skewness()`
* fBasics library: `colSkewness()`
* Advanced R script: `apply(x,2, function(col) skewness(col))`

## Kurtosis

Same story as with Skewness.

* Default R script: `kurtosis()`
* fBasics library: `colKurtosis()`
* Advanced R script: `apply(x,2, function(col) kurtosis(col))`

### Other methods

# Correlation

R code: `cor()`

# Regression

R code: `summary(lm(formula = y ~ x)`

## Beta

* R script: https://github.com/vladislavpyatnitskiy/stockanalytics/blob/main/Beta%20calculation.R

# Normality test

## Jacque-Bera test

Mostly used by economists.

* R script: `jarqueberaTest()` or `jbTest()`

## Shapiro-Wilk test

* R script: `shapiroTest()`
* My R script: https://github.com/vladislavpyatnitskiy/stockanalytics/blob/main/Normality%20Tests/Shapiro-Wilk%20Test.R

## Kolmogorov-Smirnov test

Often used in Life Sciences.

* R script: `ksnormTest()`

# Securities & Portfolio Performance Assessment

Here are represented scripts to calculate ratios that enable to assess performance of the financial instruments. 

## Sharpe ratio

The most popular ratio to assess asset and portfolio performance. It is a ratio of market premium (Rp - Rf, difference between asset/portfolio return and risk free rate) and standard deviation of the asset/portfolio. The higher Sharpe, the better the performance has been for the selected period. 

* R script: https://github.com/vladislavpyatnitskiy/stockanalytics/blob/main/Securities%20%26%20Portfolio%20Performance/Sharpe%20Ratio.R

## Treynor ratio

Alternative to Sharpe ratio, where denominator is beta of the asset/portfolio.

* R script: https://github.com/vladislavpyatnitskiy/stockanalytics/blob/main/Securities%20%26%20Portfolio%20Performance/Treynor%20ratio.R

## Sortinto ratio

The least popular ratio due to its complexity to calculate.