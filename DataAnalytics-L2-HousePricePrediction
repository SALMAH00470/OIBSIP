# House Price Prediction with Linear Regression

**Intern:** Salamatu Adams
**Track:** Data Analytics
**Task:** Level 2, Task 1: House Price Prediction
**Internship:** Oasis Infobyte (OIBSIP)

## Project Overview
This project builds and evaluates a Linear Regression model that predicts house sale prices from features such as living area, quality, garage capacity, age and neighbourhood.

## Dataset
House Prices: Advanced Regression Techniques (Ames Housing data), Kaggle: https://www.kaggle.com/c/house-prices-advanced-regression-techniques

I used `train.csv`, which has 1,460 houses and 81 columns. The target is SalePrice (US dollars).

## Tools Used
Python, pandas, NumPy, scikit-learn, matplotlib, seaborn, Jupyter Notebook

## What the Notebook Covers
- Data loading, missing-value check and descriptive statistics
- Distribution of the target variable (SalePrice)
- Feature selection discussion, based on correlations with SalePrice
- Missing values handling and One-Hot Encoding of Neighborhood
- Correlation heatmap
- 80/20 train/test split and Linear Regression training
- Evaluation with MSE, RMSE and R²
- Actual vs predicted scatter plot and residual plot
- Coefficient analysis
- Bonus: comparison with Ridge and Lasso
- Conclusion and recommendations

## Selected Features
OverallQual, GrLivArea, GarageCars, TotalBsmtSF, FullBath, HouseAge (created as YrSold minus YearBuilt), YearRemodAdd and Neighborhood (one-hot encoded into 24 columns), giving 31 model features.

## Results
| Metric | Value |
|---|---|
| R² (test) | 0.829 |
| R² (train) | 0.806 |
| RMSE | about $36,204 |
| MSE | about 1.31 billion |

| Model | RMSE | R² |
|---|---|---|
| Linear Regression | 36,204.48 | 0.829 |
| Ridge (alpha=10) | 36,218.29 | 0.829 |
| Lasso (alpha=100) | 36,184.18 | 0.829 |

## Key Insights
- The model explains about 83% of the variation in house prices, and the train and test scores are close, so there is no sign of overfitting.
- Quality, living area and neighbourhood have the strongest effects on price. Houses in StoneBr, NridgHt, NoRidge and Veenker are predicted to sell for much more than the baseline neighbourhood.
- The model underpredicts expensive houses, and the errors widen as prices rise.
- Ridge and Lasso gave the same R² as plain Linear Regression, so the simpler model is enough for this feature set.
