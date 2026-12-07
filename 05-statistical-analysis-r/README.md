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
In development. Descriptive statistics completed.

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

### Next Steps

- Hypothesis testing of late payment rates and transaction values between groups.
- Correlation analysis.
- Regression models.
