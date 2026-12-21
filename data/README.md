# Input Data

## Data Sources

Kaggle Store Sales - Time Series Forecasting:
https://www.kaggle.com/competitions/store-sales-time-series-forecasting/data

Required files:
- train.csv
- test.csv
- stores.csv
- transactions.csv
- holidays_events.csv
- oil.csv

Additional historical oil price data from FRED:
https://fred.stlouisfed.org/series/DCOILWTICO

Download DCOILWTICO.csv with observations before January 2013.

## Databricks Setup

Upload all seven CSV files to:

/Volumes/workspace/default/kaggle_raw/

Alternatively, update the input paths consistently
in the notebooks.

## Evaluation Period

The final holdout covers 31 July to 15 August 2017
and is extracted from the historical training data.

## Data Availability

Raw datasets are not distributed in this repository.
They are available from the original sources, subject
to their access and redistribution conditions.

Delta tables and engineered features are generated
by the project notebooks.
