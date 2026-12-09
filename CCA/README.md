# Financial Analytics CCA – Equity Portfolio Analysis in Snowflake

## Project Overview

This repository contains the code, SQL queries, and supporting data for the Financial Analytics CCA project. The project analyses five assigned equities, the NIFTY 50 benchmark, and Solana (SOL_USD) using Snowflake SQL and Python in Google Colab.

The workflow covers data preparation, return calculations, descriptive statistics, correlation analysis, risk measurement, portfolio analysis, and anomaly analysis.

## Repository Structure

```text
Financial-Analytics---CCA/
└── CCA/
    ├── CSV Files/
    │   └── Raw and/or supporting CSV datasets
    ├── Python file/
    │   └── Google Colab notebook or Python scripts
    └── SQL Queries/
        └── Snowflake SQL worksheets and query files
```

The exact filenames may vary depending on the files uploaded to each folder.

## Instruments Analysed

### Assigned equities
- BAJAJ_AUTO
- TATACONSUM
- GAIL
- ITC
- WIPRO

### Benchmark
- NIFTY 50 (`NSEI`)

### Cryptocurrency
- Solana (`SOL_USD`)

## Tools and Technologies

- **Snowflake SQL** – data storage, cleaning, transformations, return calculations, and financial analysis.
- **Google Colab / Python** – numerical analysis, portfolio calculations, and visualisations.
- **Pandas and NumPy** – data manipulation and numerical calculations.
- **Matplotlib** – charts and visualisations.
- **SciPy** – numerical optimisation, where used in the portfolio analysis.

## Analysis Workflow

1. **Data ingestion:** Load the supplied market-price CSV data into Snowflake.
2. **Data cleaning:** Validate records, prepare dates, remove duplicates where applicable, and align instruments to a common trading-date range.
3. **Returns:** Calculate daily logarithmic returns.
4. **Descriptive statistics:** Calculate mean, median, standard deviation, skewness, and kurtosis.
5. **Correlation and visualisation:** Examine relationships between instruments and visualise price movements and correlations.
6. **Risk analysis:** Calculate historical and parametric Value at Risk (VaR), and the assigned credit expected-loss scenarios.
7. **Portfolio analysis:** Calculate annualised returns, covariance, portfolio weights, risk/return measures, beta, and rolling volatility.
8. **Advanced analysis:** Identify statistical return anomalies and compare the cryptocurrency with the equity basket.

## How to Use

### Snowflake SQL

1. Open Snowflake and select the appropriate warehouse, database, and schema for your environment.
2. Open the SQL files in `CCA/SQL Queries/`.
3. Execute the statements in the required order. Start with database/table setup and data loading, then run cleaning and analysis queries.
4. Update file paths, stage names, database names, or schema names if your Snowflake environment differs.

### Google Colab / Python

1. Open [Google Colab](https://colab.research.google.com/).
2. Upload or open the notebook/script from `CCA/Python file/`.
3. Upload the required CSV data from `CCA/CSV Files/` or connect to the location used by the notebook.
4. Run the notebook cells in order.

Install Python dependencies, if required, with:

```bash
pip install -r requirements.txt
```

## Data and Reproducibility

The `CCA/CSV Files/` folder contains the data files included with this project. The SQL worksheets and Python notebook document the analysis workflow.

Results may vary if the input data, date range, data-cleaning rules, or analysis parameters are changed. Use the assignment-specific parameters and supplied data when reproducing the reported results.

## Assignment Parameters

The report uses the parameters assigned for roll number **34**. These include the assigned five-equity basket, SOL_USD, a 6.4% risk-free rate, 99% VaR confidence, a 9-trading-day VaR horizon, a 50% maximum single-stock weight, and the assigned credit-risk assumptions. Refer to the project report and SQL worksheets for the complete parameter values and calculations.

## Important Notes

- Do not commit passwords, Snowflake credentials, access tokens, private keys, or other secrets.
- Only upload datasets that you are permitted to share.
- If the original dataset is too large or restricted, provide an approved download location instead of committing it.
- The repository is intended to document the academic project and support review of its SQL and Python workflow.

## Author

**Meghana Kiranchand**  
BMS Institute of Technology and Management  
Financial Analytics CCA
