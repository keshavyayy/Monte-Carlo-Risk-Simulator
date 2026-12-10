# Monte-Carlo-Risk-Simulator

# Monte Carlo Portfolio Risk Simulator

A Python notebook that uses historical NSE price data to simulate 100,000 one-year scenarios for a portfolio of NIFTY 50 stocks, measure its downside risk and compare ways of splitting money across the stocks.

## What it does

- Downloads 5 years of adjusted daily prices from Yahoo Finance
- Estimates drift, volatility and correlation from log returns
- Simulates correlated price paths using Geometric Brownian Motion and Cholesky decomposition
- Compares three portfolios: equal weight, minimum volatility and maximum Sharpe ratio
- Plots the efficient frontier
- Reports 1-day and 1-year VaR and CVaR at 95% and 99%

## Stocks used

Reliance, TCS, HDFC Bank, ICICI Bank, Infosys, ITC, Sun Pharma and Maruti Suzuki.

## Method

Each stock follows GBM, with daily steps:

```
S(t+dt) = S(t) * exp((mu - sigma^2 / 2) * dt + sqrt(dt) * shock)
```

The shocks are correlated by multiplying independent standard normal draws by the Cholesky factor of the annualised covariance matrix.

Portfolios are buy-and-hold for one year. Weights are long-only, sum to 100% and are capped at 35% per stock.

| Metric | Meaning |
|---|---|
| VaR 95% | Loss that is exceeded in only 5% of scenarios |
| CVaR 95% | Average loss within that worst 5% |
| Sharpe ratio | Return above the risk-free rate per unit of volatility |

## How to run

1. Open [Google Colab](https://colab.research.google.com)
2. Upload `portfolio_risk_simulator.ipynb`
3. Click **Runtime > Run all**

To run locally:

```
pip install numpy pandas matplotlib scipy yfinance jupyter
jupyter notebook portfolio_risk_simulator.ipynb
```

## Settings

These can be changed near the top of the notebook.

| Setting | Default |
|---|---|
| `TICKERS` | 8 NSE stocks |
| `YEARS_OF_HISTORY` | 5 years |
| `INVESTMENT` | Rs 10,00,000 |
| `N_SIMS` | 100,000 |
| `RISK_FREE` | 6.1% (approx. 91-day T-bill yield, December 2026) |
| `MAX_WEIGHT` | 35% |

## Output

- Price history, correlation heatmap, efficient frontier and simulation charts
- `risk_report.csv`: risk and return figures for each portfolio
- `portfolio_weights.csv`: allocation for each portfolio

Results change with the date the notebook is run, since it pulls the latest data.

## Limitations

- GBM assumes normally distributed shocks and constant volatility and correlation, so it can understate losses in a market crash
- Expected returns estimated from past data are noisy, and the optimal weights are sensitive to them
- The portfolios are optimised and evaluated on the same estimates, with no out-of-sample backtest
- Taxes and transaction costs are ignored

## Possible improvements

- Backtest on unseen data
- Use fat-tailed shocks (Student's t)
- Model changing volatility with GARCH

## Disclaimer

This is an educational project and not investment advice.
