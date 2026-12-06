# Kaggle

My Kaggle competition work. Each folder is one competition with its own notebooks and saved run configs.

## Store Sales: Time Series Forecasting (Corporación Favorita)

`store-sales-time-series-forecasting/`

Daily sales forecasts for every store and product family. I started from a plain baseline, then built an XGBoost model on top of engineered time-series features:

- Sales lags (1, 7, 14, 28 days) and rolling means (7, 14, 28 days) per store and family
- Rolling oil prices, since Ecuador's economy tracks oil closely
- Promotion counts, payday flags (the 15th and the last day of the month), and a window around the April 2016 earthquake

| Model | Validation RMSLE |
|---|---|
| Baseline, no external data | 1.485 |
| XGBoost with lag, rolling, oil, and calendar features (3-fold time-based CV, mean) | 0.611 |

Each run saves its config, feature list, and per-fold CV metrics in an `artifacts_<timestamp>/` folder, and experiments are tracked with MLflow. `MLE_Solution.ipynb` is the full pipeline, from loading and data checks through feature engineering, CV, and the submission file.

## House Prices: Advanced Regression Techniques

`house-prices/`

Just started. The project structure is in place; no results yet.

## Reproducing

Competition data is not committed, per Kaggle's rules. Download it from the competition page and put the CSVs where each notebook expects them, then run the notebooks top to bottom. Trained model files are not committed either; rerunning the pipeline regenerates them.
