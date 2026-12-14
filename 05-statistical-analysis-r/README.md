# Statistical Analysis with R

## Objectives
- Perform descriptive statistics.
- Conduct hypothesis testing.
- Analyze correlations.
- Develop statistical regression models.

## Tools
- R
- Tidyverse
- ggplot2
- broom
- R Markdown

## Project Status
Completed. Descriptive statistics, hypothesis testing, correlation analysis and regression models.

## Descriptive Statistics

The descriptive analysis uses the transaction-level data (4,936 active transactions) and the monthly financial summary (60 months, January 2021 – December 2025). It is documented in `notebooks/01_descriptive_statistics.Rmd`, with a PDF version in `notebooks/01_descriptive_statistics.pdf`.

### Analyses Performed

- Location, dispersion, skewness and kurtosis of transaction values
- Revenue values by customer segment and region
- Distribution of days late
- Descriptive statistics of monthly results
- Normality assessment (Shapiro-Wilk test and Q-Q plots)

### Key Results

- Transaction values are right-skewed (skewness of 2.03 for revenue and 2.14 for expenses); the median revenue transaction is R$ 8,352.70 and the median expense transaction is R$ 6,173.25
- Customer segments differ clearly (median of R$ 15,708.28 for Enterprise against R$ 4,264.83 for Individual), while regions are similar
- Late payments are delayed by 22.43 days on average, spread between 1 and 45 days
- Monthly revenue is more stable (CV of 19.5%) than expenses (29.4%) and net result (35.1%)
- Transaction values are not normally distributed in the original scale, but are close to normal after a logarithmic transformation

## Hypothesis Testing

This analysis tests statistically the differences identified in the exploratory analysis. It is documented in `notebooks/02_hypothesis_testing.Rmd`, with a PDF version in `notebooks/02_hypothesis_testing.pdf`.

### Analyses Performed

- Late payment rates by counterparty risk band, payment method and other characteristics (chi-square tests, Cramér's V and Holm adjustment)
- Revenue transaction values by customer segment, region, category and sales channel (Kruskal-Wallis, ANOVA on log values and pairwise comparisons)
- Revenue against expense transaction values (Wilcoxon and Welch t-test)
- Net margin over time (comparison of 2021 with 2025 and Spearman trend test)

### Key Results

- The counterparty risk band is significantly associated with late payments (7.70% for Low, 17.80% for Medium and 28.68% for High risk; Cramér's V = 0.20)
- The payment method is also significant, with a small effect (20.04% for Boleto against 10.50% for PIX; Cramér's V = 0.09)
- Region, sales channel, payment terms, installments, amount, recurrence, transaction type and year are not significantly associated with late payments
- Revenue values differ strongly between customer segments (epsilon squared = 0.42), but not between regions, categories or sales channels
- Revenue transactions are approximately 37% higher than expense transactions (ratio of geometric means)
- Expenses and revenue have a significant upward trend over the 60 months
- The net margin decline from 2021 to 2025 is not statistically confirmed (p = 0.15 for the comparison of years and adjusted p = 0.28 for the trend test)

## Correlation Analysis

This analysis measures the relationships between monthly variables and between transaction characteristics. It is documented in `notebooks/03_correlation_analysis.Rmd`, with a PDF version in `notebooks/03_correlation_analysis.pdf`.

### Analyses Performed

- Monthly correlations (Pearson and Spearman, with confidence intervals and Holm adjustment)
- Correlations of month-over-month changes, to remove the time trend
- Autocorrelation of monthly series (ACF and Ljung-Box test)
- Transaction-level correlations between amounts, rates, terms, installments and risk level
- Correlation of transaction characteristics with late payments and with revenue values

### Key Results

- Monthly totals are strongly correlated with their own components (number and average value of transactions), as expected by construction
- Monthly revenue and expenses have a weak correlation (r = 0.28) that is not significant after adjustment, and they are practically independent month to month
- Part of the correlations between monthly variables is explained by the common growth over time
- Monthly revenue has no significant autocorrelation (Ljung-Box p = 0.18), which limits forecasts based only on its own past
- Apparent correlations between taxes, discounts and amounts disappear within each transaction type
- The risk level is the only characteristic with a relevant correlation with late payments (rho = 0.20), and customer size is strongly correlated with revenue values (rho = 0.65)

## Regression Models

This analysis quantifies the relationships identified in the previous steps with explanatory models. It is documented in `notebooks/04_regression_models.Rmd`, with a PDF version in `notebooks/04_regression_models.pdf`.

### Analyses Performed

- Nested logistic regression models for late payment, with likelihood ratio tests, odds ratios, predicted probabilities and calibration
- Linear regression of revenue and expense transaction values on a logarithmic scale, with residual diagnostics
- Linear time trend of monthly revenue and expenses

### Key Results

- The risk band and the payment method explain late payments; the other characteristics do not add information (p = 0.88)
- Compared with Low risk, the odds of late payment are 2.59 times higher for Medium and 4.80 times higher for High risk; compared with PIX, they are 2.12 times higher for Boleto
- The model has modest discrimination (AUC = 0.67, measured on the same data used to fit it)
- The customer segment explains approximately 41.5% of the variation in revenue values (log scale); the typical Enterprise value is 3.61 times the Individual value
- Monthly revenue grows by approximately R$ 2,043 and expenses by R$ 1,786 per month

### Next Steps

- Predictive analytics project: evaluate late payment models on a later period and compare revenue forecasting methods with simple baselines.
