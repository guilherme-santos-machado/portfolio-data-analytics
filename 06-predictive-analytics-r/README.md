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
In development. Data preparation, baselines and late payment models completed.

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

## Late Payment Models

This step develops models to predict late payment when a transaction is created. It is documented in `notebooks/02_late_payment_models.Rmd`, with a PDF version in `notebooks/02_late_payment_models.pdf`.

### Analyses Performed

- Three logistic regression models with increasing numbers of predictors (risk and method, plus payment history, and all predictors)
- Random Forest with `mtry` and `min_n` selected by 5-fold cross-validation
- Comparison of all models with the baselines on the 2025 test period (AUC, Brier score and log loss)
- Permutation importance and calibration by groups of predicted probability

### Key Results

- No model improves on the baseline rate by risk band and payment method (AUC = 0.662)
- Logistic regression with risk and method is equivalent (AUC = 0.660) and provides interpretable odds ratios
- Payment history adds almost nothing (cross-validated AUC of 0.676 against 0.672, within the standard error)
- Using all predictors (AUC = 0.637) and the Random Forest (AUC = 0.607) perform worse than the simpler models
- The model orders risk correctly (observed late rates from 6.1% to 25.6% across five groups), but underestimates the 2025 rate (13.1% predicted against 14.95% observed)

### Next Steps

- Revenue and expense forecasting (ETS and ARIMA).
