Welcome to the stockanalytics wiki!

# 1. Descriptive Statistics

## 1.1 Mean

* Default R script: `mean(x)`
* Advanced R script: `apply(x,2, function(col) mean(col))`

## 1.2 Median

* Default R script: `median(x)` or `quantile(x, 0.5)`

## 1.3 Mode

Rarely used in Finance, but can be referred as the 'height' of distribution, representing the most frequent observation value.  

* Default R script: `mode(x)` 

## 1.4 Standard Deviation

* Default R script: `sd()`
* Advanced R script: `apply(x,2, function(col) sd(col))`

## 1.5 Skewness

Comparing to previous statistical measures, skewness can be applied to only one set at the time. However, this functional limitation is possible to overcome without any libraries using `apply()`. Otherwise, try timeSeries library with `colSkewness()`.

* Default R script: `skewness()`
* fBasics library: `colSkewness()`
* Advanced R script: `apply(x,2, function(col) skewness(col))`

## 1.6 Kurtosis

Same story as with Skewness.

* Default R script: `kurtosis()`
* fBasics library: `colKurtosis()`
* Advanced R script: `apply(x,2, function(col) kurtosis(col))`

## 1.7 Other methods

# 2. Correlation

R code: `cor()`

# 3. Regression

R code: `summary(lm(formula = y ~ x)`

## 3.1 Beta

* R script: https://github.com/vladislavpyatnitskiy/stockanalytics/blob/main/Beta%20calculation.R

# 4. Normality test

## 4.1 Jacque-Bera test

Mostly used by economists.

* R script: `jarqueberaTest()` or `jbTest()`

## 4.2 Shapiro-Wilk test

* R script: `shapiroTest()`
* My R script: https://github.com/vladislavpyatnitskiy/stockanalytics/blob/main/Normality%20Tests/Shapiro-Wilk%20Test.R

## 4.3 Kolmogorov-Smirnov test

Often used in Life Sciences.

* R script: `ksnormTest()`

# 5. Securities & Portfolio Performance Assessment

Here are represented scripts to calculate ratios that enable to assess performance of the financial instruments. 

## 5.1 Sharpe ratio

The most popular ratio to assess asset and portfolio performance. It is a ratio of market premium (Rp - Rf, difference between asset/portfolio return and risk free rate) and standard deviation of the asset/portfolio. The higher Sharpe, the better the performance has been for the selected period. 

* R script: https://github.com/vladislavpyatnitskiy/stockanalytics/blob/main/Securities%20%26%20Portfolio%20Performance/Sharpe%20Ratio.R

## 5.2 Treynor ratio

Alternative to Sharpe ratio, where denominator is beta of the asset/portfolio. 

The drawback of the ratio is the unsuitability for assets with negative beta coefficient to market as it makes their values ambiguous to interpret. Meanwhile, values of the Sharpe's standard deviation can never be negative.

* R script: https://github.com/vladislavpyatnitskiy/stockanalytics/blob/main/Securities%20%26%20Portfolio%20Performance/Treynor%20ratio.R

## 5.3 Sortinto ratio

The least popular ratio due to its complexity to calculate.

* R script: https://github.com/vladislavpyatnitskiy/stockanalytics/blob/main/Securities%20%26%20Portfolio%20Performance/Sortino%20Ratio.R