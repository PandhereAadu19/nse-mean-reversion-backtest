# Mean-Reversion Backtest on NSE Stocks

## Question
Do stocks that fell over the last 5 days bounce back compared with stocks that rose?

## Data
- 20 large NSE-listed companies
- Daily closing prices from Yahoo Finance (`yfinance`)
- January 2019 to December 2026

## Method
1. **Signal:** negative of each stock's 5-day return.
2. **Positions:** rank stocks daily, buy the weaker ones and short the stronger ones, using 100% total exposure.
3. **Backtest:** positions decided at one day's close earn the next day's return.
4. **Costs:** 0.10% of traded value in the base case.

## Results (0.10% cost)

| Measure | Value |
|---|---|
| Sharpe before costs | 0.27 |
| Sharpe after costs | -1.56 |
| Sharpe after costs, 2019-2023 | -1.48 |
| Sharpe after costs, 2024 onwards | -1.74 |
| Max drawdown, 2019-2023 | -47.5% |
| Max drawdown, 2024 onwards | -33.1% |
| Average daily turnover | 60% |

## Cost sensitivity (full period)

| Cost | Sharpe | Max drawdown |
|---|---|---|
| 0.05% | -0.65 | -41.3% |
| 0.10% | -1.56 | -64.7% |
| 0.20% | -3.39 | -89.0% |
| 0.30% | -5.20 | -96.6% |

## Conclusion
The signal was weakly positive before costs but lost money at every tested cost level. Frequent trading outweighed the small gain, so the signal is **rejected**.

## Limitations
- The stocks are large companies chosen today (survivorship bias).
- Overnight short selling in the Indian cash market is restricted in practice. Futures would need separate modelling.
- Assumes trades happen at the same closing price used to calculate the signal.
- Costs are a flat assumption and ignore market impact.

## How to run
Open `Quant_Research_Project.ipynb` in Google Colab and run the cells in order. Results may differ slightly as Yahoo Finance data updates.
