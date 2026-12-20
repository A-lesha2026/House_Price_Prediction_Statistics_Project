# House Price Prediction: Statistics, Probability and Uncertainty

A semester project that studies house prices with descriptive statistics, probability, correlation, two regression models (Linear Regression and Random Forest) and a 95% prediction interval.

**Team:**Alesha\_Ali, Maryam\_Shabbir · **Course:** Data\_Science · **Date:** December 2026

## Problem

How are house prices distributed, how likely is each price range, and can a model predict the price of a house from a few features, with an honest measure of uncertainty?

## Data

* Source: Kaggle House Prices dataset, file `train.csv` (https://www.kaggle.com/c/house-prices-advanced-regression-techniques/data)
* 1,460 houses, 81 columns, target `SalePrice`
* Features used: `OverallQual`, `GrLivArea`, `GarageCars`, `TotalBsmtSF`, `FullBath`
* Cleaning: kept 5 complete numeric features and left out sparse columns (for example `Alley`, filled for only 91 houses)
* Split: 1,168 training / 292 testing (80/20, `random\_state=42`)

## Method

1. Descriptive statistics (mean, median, mode, variance, std, range, quartiles, IQR, skewness, kurtosis)
2. Histogram and box plot
3. Probability of price bands and z-scores
4. Normal distribution check
5. Correlation and scatter plot
6. Linear Regression and Random Forest (50 trees), compared with R² and RMSE
7. 95% prediction interval and 95% confidence interval for the mean

## Key results

|Item|Value|
|-|-|
|Mean / Median / Std|$180,921 / $163,000 / $79,443|
|Skewness / Kurtosis|1.88 / 6.54|
|Houses below $100k / $100k to $200k / above $200k|7.8% / 62.9% / 29.2%|
|Houses with z-score above 3|22|
|Strongest correlations with price|OverallQual 0.79, GrLivArea 0.71|
|Linear Regression test R² / RMSE|0.791 / $40,051|
|Random Forest test R² / RMSE|0.888 / $29,350|
|Example prediction|$141,659 (95% interval $72,811 to $210,507)|
|95% CI for mean price|$176,843 to $184,999|

## Screenshots

|Histogram|Box plot|
|-|-|
|!\[Histogram](images/histogram.png)|!\[Box plot](images/boxplot.png)|

|Normal curve|Living area vs price|
|-|-|
|!\[Normal curve](images/normal-curve.png)|!\[Scatter](images/scatter-area-vs-price.png)|

!\[Actual vs predicted](images/actual-vs-predicted.png)

## How to run

```bash
pip install pandas numpy scipy matplotlib scikit-learn jupyter
# put train.csv in the same folder as the notebook
jupyter notebook Untitled3.ipynb
```

Run all cells in order.

## Limitations

Only five features, skewed prices, an untuned Random Forest, a single train/test split, and one dataset. See the report for details.

## Files

* `Untitled3.ipynb` (rename it, for example `house\_price\_analysis.ipynb`): the notebook
* `train.csv` or a link to it
* `images/`: result plots
* `report.pdf`, `AI\_use\_log.pdf`: project documents (optional)

