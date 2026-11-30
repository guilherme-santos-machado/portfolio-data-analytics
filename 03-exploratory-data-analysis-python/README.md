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
Dataset validation completed. Exploratory data analysis of the monthly financial summary completed.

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

## Exploratory Data Analysis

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
- Net margin declined from 63.20% (2021) to 51.77% (2025), as expenses grew approximately 48% while revenue grew approximately 13%
- Transaction volume was stable across years, so revenue changes are mainly associated with the average transaction value
- Outliers identified: March 2024 (high revenue and average transaction value) and December 2024 (high expenses)

### Next Steps

- Analyze the transaction-level dataset by category, region and customer segment.
- Investigate payment delays and the late payment target variable.