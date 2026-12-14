# Predictive Analytics with R

## Objectives
- Develop predictive models.
- Perform time series forecasting.
- Apply machine learning techniques.
- Evaluate model performance.

## Tools
- R
- Forecast
- Tidymodels
- Random Forest

## Project Status
In development. Data preparation and baselines completed.

## Data Preparation and Baselines

This step prepares the data for late payment prediction and revenue forecasting, and defines the baselines that the models must improve on. It is documented in `notebooks/01_data_preparation.Rmd`, with a PDF version in `notebooks/01_data_preparation.pdf`. The modeling dataset is saved in `data/processed/late_payment_model_data.csv`.

### Analyses Performed

- Time-based split: training period from 2021 to 2024 and test period in 2025
- Predictors limited to information available when the transaction is created, including the previous payment history of the counterparty
- Late payment baselines (constant rate, rate by risk band, and rate by risk band and payment method)
- Forecasting baselines for monthly revenue and expenses (mean, naive, seasonal naive and drift)

### Key Results

- 3,951 training transactions (late rate of 15.08%) and 903 test transactions (late rate of 14.95%)
- Best late payment baseline: rate by risk band and payment method (AUC = 0.662, Brier score = 0.1219)
- Best revenue baseline: mean of the training period (MAPE of 12.4%)
- Best expense baseline: seasonal naive (MAPE of 17.3%)

### Next Steps

- Late payment models (logistic regression and Random Forest).
- Revenue and expense forecasting (ETS and ARIMA).
