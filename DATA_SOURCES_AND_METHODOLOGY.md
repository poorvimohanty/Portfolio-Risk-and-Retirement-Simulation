 Data Sources and Methodology

1. Data Sources

Historical Asset Prices
- Source: Yahoo Finance
- Frequency: Monthly
- Period: December 2021 – November 2026
- Assets:
  - VTI – Vanguard Total Stock Market ETF
  - AGG – iShares Core US Aggregate Bond ETF
  - GLD – SPDR Gold Shares
  - AAPL – Apple Inc.
  - MSFT – Microsoft Corporation
  - NVDA – NVIDIA Corporation
- Benchmark: SPY – SPDR S&P 500 ETF

Adjusted closing prices were used to calculate monthly returns.

Risk-Free Rate
- Source: Federal Reserve Economic Data (FRED)
- Series: TB3MS – 3-Month Treasury Bill Secondary Market Rate
- Frequency: Monthly
- The annual percentage rate was converted into a monthly rate for analysis.

2. Data Preparation

Historical price data and risk-free rates were imported into Excel and organised into separate worksheets.

The adjusted closing prices were used to calculate monthly returns.

Monthly return formula:

Monthly Return = (Current Month Price / Previous Month Price) − 1

The annual risk-free rate was converted into a monthly rate by dividing it by 100 and then by 12.

3. Statistical Analysis

The following descriptive statistics were calculated:
- Mean
- Median
- Standard deviation
- Variance
- Minimum return
- Maximum return

A correlation matrix was created to examine relationships between the assets.

Regression analysis was performed using SPY as the benchmark to calculate:
- Beta
- Alpha (monthly intercept)
- R-squared

4. Portfolio Analysis

Portfolio returns and risk were calculated using the asset weights and historical return data.

A covariance matrix was calculated to measure how asset returns move together.

Portfolio variance was calculated using the covariance matrix and portfolio weights.

The Sharpe ratio was calculated using the portfolio's monthly return, average monthly risk-free rate and monthly standard deviation.

5. Portfolio Optimisation

Excel Solver was used to identify the minimum-variance portfolio.

- Objective: Minimise portfolio variance.
- Changing cells: Asset weights.
- Constraint: Total portfolio weight must equal 100%.
- Asset weights were restricted to non-negative values.

6. Monte Carlo Simulation

A Monte Carlo simulation was performed using 1,000 simulated investment paths over 120 months.

The model used:
- Monthly portfolio return as the expected return.
- Optimised portfolio standard deviation as the risk estimate.
- Normally distributed random monthly returns.
- A fixed monthly contribution of $500.
- A retirement target of $150,000.

The probability of reaching the retirement target was estimated by calculating the proportion of simulations that reached or exceeded the target.

7. Model Assumptions

- Monthly contributions remain fixed throughout the investment period.
- Expected returns and standard deviation remain constant.
- Monthly returns follow a normal distribution.
- Contributions are added at the end of each month.
- Historical data is used as the basis for estimating future performance.

8. Limitations

- Historical performance does not guarantee future results.
- Actual market returns may not follow a normal distribution.
- The model excludes taxes, transaction costs and inflation.
- Minimum-variance optimisation may produce concentrated asset allocations.
- Simulation results depend on the assumptions and inputs used.

This model is an educational project and does not constitute investment advice.