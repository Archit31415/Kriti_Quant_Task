# My Trading Strategy Backtest

This is a project where I backtested a statistical arbitrage (pairs trading) strategy on the Indian IT stock market. I wanted to see if I could find profitable trading opportunities by analyzing the relationships between different tech stocks.

## What This Code Does

I wrote a Jupyter Notebook (`Strategy_Backtest.ipynb`) to automate the entire process:

1. **Data Collection:** I used `yfinance` to download 5 years of historical price and volume data for major Indian IT companies like TCS, Infosys, HCL Tech, Wipro, and others.
2. **Analysis:** I used statistical tests (like Cointegration) to find pairs of stocks that move together mathematically.
3. **Backtesting:** I ran a simulation to see how the strategy would have performed if I had actually traded it over that period.

## My Results

The backtest produced good results. Here is a summary of the performance from my simulation:

* **Total Return:** 133.90%
* **Final Capital:** ₹233,895.19 (starting from ₹100,000)
* **Sharpe Ratio:** 0.78
* **Max Drawdown:** -22.77%
* **Total Trades:** 117

## Libraries I Used

* `pandas` & `numpy` (for data handling)
* `yfinance` (to get stock data)
* `statsmodels` (for the statistical math)
* `matplotlib` & `seaborn` (for plotting charts)
