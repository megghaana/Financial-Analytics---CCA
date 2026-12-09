
# Financial Analytics CCA – Equity Portfolio Analysis

## 1. Project Overview

This repository contains the code, SQL queries, and supporting datasets for the Financial Analytics CCA project.

The project analyses five assigned equities, the NIFTY 50 benchmark, and Solana cryptocurrency using **Snowflake SQL, Python, and Google Colab**.

The analysis covers data cleaning, return calculations, descriptive statistics, correlation analysis, risk measurement, portfolio optimisation, and anomaly detection.

## 2. Instruments Analysed

### Assigned Equities
- BAJAJ_AUTO
- TATACONSUM
- GAIL
- ITC
- WIPRO

### Market Benchmark
- NIFTY 50 (`NSEI`)

### Cryptocurrency
- Solana (`SOL_USD`)

## 3. Repository Structure

```text
Financial-Analytics---CCA/
│
├── README.md
├── requirements.txt
│
└── CCA/
    ├── CSV Files/
    │   └── Raw and supporting datasets
    │
    ├── Python file/
    │   └── Google Colab notebook and Python scripts
    │
    └── SQL Queries/
        └── Snowflake SQL worksheets and queries
```

## 4. Tools and Technologies

| Technology | Purpose |
|---|---|
| Snowflake SQL | Data storage, cleaning, transformations and financial calculations |
| Python | Numerical analysis and portfolio calculations |
| Google Colab | Executing Python notebooks |
| Pandas | Data manipulation and processing |
| NumPy | Numerical computations |
| Matplotlib | Data visualisation |
| SciPy | Numerical optimisation |

## 5. Project Methodology

The project follows these major stages:

### A. Data Ingestion and Platform
- Load the supplied market-price dataset into Snowflake.
- Create the required database, schema, and tables.
- Examine the dataset and instrument-wise record counts.

### B. Data Cleaning
- Validate the raw market data.
- Handle duplicate records where applicable.
- Convert timestamps into appropriate date formats.
- Align all instruments using common trading dates.
- Prepare the cleaned dataset for return calculations.

### C. Descriptive Statistics
Calculate the following statistics for the assigned equities:

- Mean
- Median
- Standard deviation
- Skewness
- Kurtosis

Interpret the return distributions and identify the fattest-tailed stock.

### D. Exploratory Data Analysis and Visualisation
- Calculate the correlation matrix.
- Generate a correlation heatmap.
- Compare normalised base-100 price movements.
- Analyse the candlestick chart of an assigned stock.

### E. Risk Analytics
- Calculate historical Value at Risk (VaR).
- Calculate parametric Value at Risk.
- Evaluate one-day and multi-day VaR.
- Analyse the difference between historical and parametric estimates.
- Calculate credit expected loss under the assigned scenario.

### F. Portfolio Analysis
- Calculate annualised returns.
- Generate the covariance matrix.
- Analyse minimum-variance and maximum-Sharpe portfolios.
- Evaluate portfolio weights, returns, risk, and Sharpe ratios.
- Calculate beta values against the NIFTY 50 benchmark.
- Examine rolling volatility.

### G. Advanced Analysis
- Identify anomalous returns.
- Analyse anomaly counts and observations.
- Compare cryptocurrency and equity-market behaviour.
- Discuss blockchain and big-data applications.

### H. Conclusions
Summarise the major findings and provide a recommendation based on the calculated risk, return, correlation, and portfolio results.

## 6. Assignment Parameters

The analysis uses the parameters assigned for **Roll Number 34**.

| Parameter | Assigned Value |
|---|---:|
| Five-stock basket | BAJAJ_AUTO, TATACONSUM, GAIL, ITC, WIPRO |
| Cryptocurrency | SOL_USD |
| Risk-free rate | 6.4% |
| VaR confidence | 99% |
| VaR holding horizon | 9 trading days |
| Maximum single-stock weight | 50% |
| Probability of Default | 5% |
| Recovery Rate | 65% |
| Loss Given Default | 35% |
| Exposure at Default | ₹9,00,000 |
| VaR Notional Position | ₹10,00,000 |

## 7. How to Run the Project

### Snowflake SQL

1. Open Snowflake.
2. Select the appropriate warehouse, database, and schema.
3. Open the SQL files available in `CCA/SQL Queries/`.
4. Execute the queries in the required order.
5. Verify the generated tables, views, and analytical results.

Update database names, schema names, stages, or file paths if your Snowflake environment differs.

### Python / Google Colab

1. Open [Google Colab](https://colab.research.google.com/).
2. Upload or open the notebook from `CCA/Python file/`.
3. Upload the required CSV datasets from `CCA/CSV Files/`.
4. Install any missing dependencies.
5. Execute the notebook cells in sequence.

Install the dependencies using:

```bash
pip install -r requirements.txt
```

## 8. Data and Reproducibility

The `CCA/CSV Files/` directory contains the datasets included with the project.

The `CCA/SQL Queries/` directory contains the Snowflake SQL worksheets used for data preparation and financial analysis.

The `CCA/Python file/` directory contains the Python notebook and scripts used for numerical analysis and visualisation.

The results depend on the supplied dataset, analysis period, cleaning procedures, and assigned parameters.

## 9. Important Notes

- Do not upload Snowflake passwords, authentication tokens, private keys, or other credentials.
- Only share datasets that you are permitted to distribute.
- Use the SQL worksheets and Python notebook to reproduce and verify the analysis.
- Refer to the final CCA report for detailed interpretations, visualisations, and conclusions.

## 10. Author

**Meghana Kiranchand**  
BMS Institute of Technology and Management  
Financial Analytics CCA
