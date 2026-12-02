# New setup with Backtrader

Then install Backtrader (https://github.com/mementum/backtrader)

```
python3 -m pip install backtrader, jupyterlab, matplotlib, yfinance
```

# Setup

Install python (latest version). Use: https://docs.python.org/3/using/mac.html
Then follow the instructions below to install `backtesting` (for doing strategy backtests and graphing) and `jupyterlab` for using Jupyter notebooks.

```
python3 -m pip install backtesting, jupyterlab, yfinance
```

Now you can run jupyter locally: `jupyter lab` OR `python3 -m jupyterlab`  
Which should open a Chrome tab: http://localhost:8888

# Backtesting

Start by copying this tutorial into a new Jupyter notebooks: https://kernc.github.io/backtesting.py/doc/examples/Quick%20Start%20User%20Guide.html
This is already done here: `2026_09_23_backtesting_example.ipynb`

# Notebooks

## 2026_09_30_ewm_sma.ipynb

Simple sma crossover. (Meant to make it ewm/sma but didn't get to it.)

## 2026_10_14a_mom_mr.ipynb

Simple momentum / mean reversion strategy.

## 2026_10_14b_yfinance.ipynb

Loading yfinance data.

## 2026_10_14c_mom_mr_yf.ipynb

Same as `2026_10_14a_mom_mr.ipynb`, but using yfinance data. Identical result.

## 2026_10_21a_mom_mr_wf.ipynb

Same, but now with a walk-forward step!

# Alexei TODOs

* Use CCXT
* Consider using `yahooquery`? Are there official price dumps from exchanges? Or maybe just use their APIs directly?
