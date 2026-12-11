# Exploratory Data Analysis with Python

## Objectives
- Clean and prepare financial data.
- Perform exploratory data analysis.
- Identify patterns and outliers.
- Create data visualizations.

## Tools
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Project Status
Dataset validation completed. Exploratory data analysis of the monthly financial summary and of the transaction-level data, and the time-based segment analysis, completed.

## Dataset Validation

The financial dataset was loaded and validated using Python and Pandas.

### Validation Procedures

The following checks were performed:

- Dataset dimensions verification
- Initial and final records inspection
- Data types and missing values analysis
- Duplicate transaction ID verification
- Descriptive statistical analysis
- Financial amount consistency checks
- Transaction date range verification

### Validation Results

- Total records: 5,000
- Total columns: 29
- Duplicate transaction IDs: 0
- Financial amount consistency: Passed
- Dataset period: January 2021 – December 2025
- Monthly coverage: 60 months

The validation process confirmed that the dataset dimensions and financial consistency checks matched the expected results.

## Exploratory Data Analysis – Monthly Summary

The exploratory analysis uses the monthly financial summary (60 months, January 2021 – December 2025) and is documented in `notebooks/02_exploratory_data_analysis.ipynb`.

### Analyses Performed

- Dataset structure and overview
- Financial performance analysis (monthly and overall net margin)
- Annual performance and Year-over-Year (YoY) growth
- Monthly seasonality and 12-month moving average
- Correlation analysis and coefficient of determination (R²)
- Average transaction value analysis
- Outlier detection (IQR method and modified Z-score)

### Key Results

- Total revenue: R$ 31,615,439.54
- Total expenses: R$ 13,575,767.20
- Total net result: R$ 18,039,672.34
- Overall net profit margin: 57.06%
- Best year: 2024 (net result of R$ 4,248,363.69)
- Net margin declined from 63.20% (2021) to 51.77% (2025), as expenses grew approximately 48% while revenue grew approximately 13%; this decline is descriptive and was not statistically confirmed in the statistical analysis in R (project 05)
- Transaction volume was stable across years, so annual revenue changes are mainly associated with the average transaction value (month-to-month changes are driven mainly by the number of revenue transactions)
- Outliers identified: March 2024 (high revenue and average transaction value) and December 2024 (high expenses)

## Exploratory Data Analysis – Transaction Level

The transaction-level analysis uses the transactions (5,000 records), customers (350) and suppliers (90) datasets and is documented in `notebooks/03_transaction_level_eda.ipynb`.

### Analyses Performed

- Dataset preparation and reconciliation with the monthly summary
- Revenue and expenses overview
- Category analysis
- Regional analysis (revenue, expenses and net margin)
- Customer segment, industry, risk band and customer concentration analysis
- Sales channel analysis
- Payment status and days late analysis
- Late payment analysis by payment method, payment terms, risk band, transaction amount and other characteristics

### Key Results

- Software Services, Product Sales and Consulting Services generate approximately 75% of revenue
- Personnel is the main expense category (24.1% of expenses)
- The Southeast concentrates 42.2% of revenue; the Northeast has the highest net margin (66.50%) and the Central-West the lowest (44.66%)
- Enterprise and Mid-Market customers generate approximately 71% of revenue, and the top 10 customers represent only 7.58%
- Overall late payment rate: 15.06%, with an average delay of approximately 22 days
- Counterparty risk band is the factor most associated with late payments (7.7% for Low risk against 28.7% for High risk), followed by payment method (20.0% for Boleto against 10.5% for PIX)

## Time-Based Segment Analysis

This analysis combines the time dimension with categories, regions, customer segments, sales channels and payment behavior. It is documented in `notebooks/04_time_and_segment_analysis.ipynb`.

### Analyses Performed

- Revenue by category over time
- Expenses by category and their relationship with the net margin decline
- Regional evolution of revenue, expenses and net margin
- Customer segment and sales channel evolution
- Drill-down of the outlier months (March 2024 and December 2024)
- Late payment behavior over time by risk band and payment method

### Key Results

- Expenses increased from 36.8% of revenue (2021) to 48.2% (2025), with a broad-based increase; Taxes and Fees grew the most (+119%). The net margin decline itself was not statistically confirmed in project 05
- The 2025 revenue decline was concentrated in Product Sales and Training
- The South and North grew fastest in revenue, while the net margin of the Southeast fell from 69.5% to 53.7% and of the Northeast from 77.5% to 62.9%
- Direct Sales lost revenue share (34.5% to 28.4%), while Website and Referral gained
- March 2024 was influenced by a few large sales; December 2024 reflects a broad increase in costs
- The late payment rate was stable over time (13.6% to 16.4%), and the risk band and payment method effects appear consistently across the years

### Next Steps

- Test statistically whether the differences between groups are significant.
- Use the findings in the SQL, Power BI, statistical analysis and predictive analytics projects.