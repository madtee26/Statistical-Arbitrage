# Statistical Arbitrage Engine

A pairs-trading research engine that scans a universe of equities for cointegrated relationships, builds a mean-reversion spread, and backtests a z-score-based trading strategy.

## What it does

1. **Universe acquisition** — Downloads daily adjusted close prices for a list of tickers via `yfinance`. If the download fails (no network, missing tickers, delisted symbols), it automatically falls back to a simulated universe of cointegrated price series so the pipeline always runs end-to-end.
2. **Pairwise cointegration scan** — Runs the Engle-Granger test (`statsmodels.tsa.stattools.coint`) on every possible pair in the universe and ranks them by p-value.
3. **Spread construction** — For the winning pair, estimates the hedge ratio via OLS regression and builds the price spread, then verifies stationarity with an Augmented Dickey-Fuller (ADF) test.
4. **Signal generation** — Computes a rolling z-score of the spread and generates long/short signals when the z-score crosses entry/exit thresholds.
5. **Backtest** — Simulates the strategy with no look-ahead bias (signals are shifted forward one bar before being applied to returns), and reports total return and annualized Sharpe ratio.
6. **Visualization** — Plots the z-score signal series and the cumulative equity curve, saved to `best_pair_backtest.png`.

## Requirements

```
numpy
pandas
matplotlib
seaborn
statsmodels
yfinance
```

Install with:

```bash
pip install numpy pandas matplotlib seaborn statsmodels yfinance
```

`yfinance` is optional — if it isn't installed, or if data can't be downloaded, the engine automatically switches to a simulated universe so you can still run and test the strategy logic.

## Usage

```bash
python statistical_arbitrage_engine.py
```

This runs the default workflow on a basket of NIFTY 50 bluechip tickers over the last 3 years:

1. Fetches/simulates price data
2. Finds the most cointegrated pair
3. Builds the spread and z-score
4. Backtests with default entry/exit thresholds
5. Saves the result plot to `best_pair_backtest.png`

### Using it as a library

```python
from datetime import datetime, timedelta
from statistical_arbitrage_engine import PairsTradingEngine

tickers = ['RELIANCE.NS', 'TCS.NS', 'HDFCBANK.NS', 'ICICIBANK.NS', 'INFY.NS']
start = datetime.now() - timedelta(days=3 * 365)
end = datetime.now()

engine = PairsTradingEngine(tickers, start, end)
engine.fetch_universe_data()

if engine.find_best_pair():
    engine.calculate_strategy_inputs(window=30)
    engine.backtest(entry=2.0, exit_z=0.5)
```

## Configuration

| Parameter | Where | Default | Description |
|---|---|---|---|
| `tickers` | `PairsTradingEngine(...)` | NIFTY 50 bluechips | Universe of assets to scan |
| `start_date`, `end_date` | `PairsTradingEngine(...)` | last 3 years | Historical window |
| `window` | `calculate_strategy_inputs()` | 30 | Rolling window (days) for spread mean/std |
| `entry` | `backtest()` | 2.0 | Z-score threshold to open a position |
| `exit_z` | `backtest()` | 0.5 | Z-score threshold to close a position |

## How the strategy works

- **Cointegration test**: Two assets are cointegrated if a linear combination of their prices is stationary, even if each individual price series is non-stationary (a random walk). This is the statistical basis for pairs trading.
- **Hedge ratio**: Estimated via OLS regression of asset A's price on asset B's price. The slope coefficient determines how many units of B to trade against one unit of A.
- **Spread**: `spread = price_A - hedge_ratio * price_B`
- **Z-score**: `(spread - rolling_mean) / rolling_std`, measuring how far the spread has deviated from its recent average in standard-deviation units.
- **Trading logic**:
  - Enter **long the spread** (long A, short B) when z-score drops below `-entry`
  - Enter **short the spread** (short A, long B) when z-score rises above `+entry`
  - Exit when the z-score reverts back within `±exit_z`

## Output

Running the script prints:
- Universe acquisition status
- Top 5 cointegrated pairs by p-value
- ADF test result on the winning pair's spread
- Total return and annualized Sharpe ratio of the backtest
- Saves `best_pair_backtest.png`, a two-panel chart showing:
  - Z-score with entry threshold lines
  - Cumulative equity curve

## Known limitations

- Cointegration is tested over the full historical window, which introduces look-ahead bias relative to a live trading scenario — the spread relationship is not guaranteed to be stable in real time. For production use, consider walk-forward or rolling cointegration testing instead.
- Transaction costs, slippage, and position sizing/risk limits are not modeled.
- The simulated fallback universe is for testing the pipeline only and does not reflect real market dynamics.
- The script scans **all pairwise combinations** in the universe (`O(n²)`), which can be slow for large universes.

## License

MIT (or your preferred license — update as needed).
