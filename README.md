# Hybrid Time Series Forecasting

## Project Overview

This project develops and evaluates a retail sales
forecasting pipeline for 54 stores and 33 product
families, covering 1,782 individual time series
and a 16-day forecast horizon.

The solution was developed in Databricks using
PySpark, Delta Lake, LightGBM and MLflow.

## Repository Structure

| Notebook | Description |
|---|---|
| 01_Data_Preparation.ipynb | Data preparation and feature engineering |
| 02_EDA.ipynb | Exploratory data analysis |
| 03_Hybrid_Time_Series.ipynb | Baseline, time series, regression and hybrid models |
| 04_Hyperparameter_tuning.ipynb | Grid Search and HyperOpt |
| 05_Model_Evaluation.ipynb | Holdout evaluation and error analysis |
| 06_Visualizations_and_Feature_Importance.ipynb | Forecast visualisations and SHAP analysis |
| 07_Model_Deployment.ipynb | MLflow deployment and model verification |

## Modelling Approach

Four main forecasting approaches were investigated:

- Weekly seasonal-naive baseline.
- Local linear trend and Fourier seasonality models.
- Global LightGBM regression.
- Hybrid time series and LightGBM models.

Both residual-based and forecast-as-feature hybrid
architectures were evaluated.

Sales lags and rolling statistics were constructed
to remain compatible with the 16-day forecast horizon.
The regression models use a log1p target transformation,
with inverse transformation and nonnegative clipping.

## Validation Strategy

Three chronological cross-validation folds were used,
each with a 16-day validation horizon.

Grid Search and HyperOpt were compared using eight
trials each, with 24 model fits per tuning method.

Grid Search achieved the best mean validation RMSLE:

- Grid Search: 0.384025
- HyperOpt: 0.384841

## Final Holdout Results

Evaluation period: 31 July - 15 August 2017.

| Model | RMSLE | MAE |
|---|---:|---:|
| Seasonal Naive | 0.617040 | 96.54 |
| Trend + Fourier | 0.581589 | 88.89 |
| Original LightGBM | 0.428071 | 76.15 |
| Hybrid - Grid Search | 0.471103 | 75.61 |
| **LightGBM - Matched Configuration** | **0.420512** | 76.89 |

The matched LightGBM model uses the same selected
hyperparameters and comparable training configuration
as the hybrid, without its time series prediction feature.

It achieves a 31.85% reduction in RMSLE relative to
the seasonal-naive baseline and is selected for deployment.

Although the hybrid achieves the lowest MAE, its
holdout RMSLE is worse than standalone LightGBM.

## MLflow and Model Deployment

- Experiment: /Shared/Hybrid_Forecasting
- Tracked runs: 36
- Registered model: workspace.default.store_sales_forecast
- Registered version: 1

The registered PyFunc model includes preprocessing,
feature reconstruction and the trained LightGBM model.

End-to-end verification generated 28,512 forecasts
across all 1,782 series, with zero missing predictions
and zero difference from the reference predictions.

Available artifacts:

- [MLflow experiment runs](mlflow_evidence/mlflow_runs.csv)
- [Evaluation artifacts](mlflow_evidence/evaluation_artifacts.zip)
- [Registered model package](models/store_sales_forecast_v1.zip)

## Reproducing the Project

1. Obtain the original data using the instructions
   in [Data Setup](data/README.md).
2. Configure a Databricks Python environment with
   Spark, Delta Lake and Unity Catalog access.
3. Install notebook dependencies, including
   LightGBM 4.7.0, MLflow 3.12.0, statsmodels,
   HyperOpt and the required scientific Python libraries.
4. Execute notebooks 01 through 07 in order.
5. Use fresh table destinations when rebuilding
   the pipeline to avoid reusing existing checkpoints.
6. Ensure the required MLflow tracking and registry
   permissions are available.

The notebooks preserve their original execution
outputs. A complete independent rebuild in a fresh
workspace has not been separately verified.

## Limitations and Future Improvements

- Structural zero-sales periods affect trend estimation.
- Store 25 contributes substantially to the hybrid's
  deterioration on the final holdout.
- Sparse demand and abrupt product-family demand changes
  remain challenging.
- Holiday and payday evaluation covers a limited number
  of dates in the final holdout.
- Future work could explore robust trend estimation,
  adaptive training windows and regime-aware forecasting.

## Data Availability

Raw datasets are obtained from the original Kaggle
competition and FRED sources. See the data directory
for download and preparation instructions.
