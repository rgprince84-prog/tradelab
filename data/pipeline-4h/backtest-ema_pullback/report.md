# ema_pullback 4h

**Parameters:** ema_fast=20, ema_mid=50, ema_slow=200, pullback_bars=3, rsi_max=70, sl_atr_buffer=0.5, rr=2.0, max_bars=48

**Costs modelled:** spread per instrument (config), slippage 0.2 pips/pts per side, commission 0.0 GBP/round trip, same-bar SL+TP → pessimistic.  
**Sizing:** 1.0% of GBP 10,000 per trade, fixed.

## Headline

| Metric | Value |
|---|---|
| Trades | 1,362 |
| Win rate | 38.4% |
| Expectancy (R) | 0.018 |
| Profit factor | 1.030 |
| Payoff ratio | 1.652 |
| Total R | 24.821 |
| Return % | 24.821 |
| Max drawdown (R) | 72.901 |
| Max drawdown % | 72.901 |
| Sharpe (daily) | 0.270 |
| t-stat of mean R | 0.504 |
| Avg bars held | 19.477 |
| Max consecutive losses | 14 |
| Trades / month | 40.252 |
| First trade | 2024-02-22 |
| Last trade | 2026-12-18 |

![equity](equity.png)

![R distribution](r_distribution.png)

## By instrument

| instrument | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| AUDUSD | 112 | 0.375 | -0.019 | -2.082 | 19.691 |
| EURGBP | 110 | 0.318 | -0.172 | -18.869 | 20.898 |
| EURJPY | 131 | 0.351 | -0.038 | -4.971 | 20.929 |
| EURUSD | 129 | 0.403 | 0.077 | 9.949 | 16.053 |
| GBPJPY | 129 | 0.326 | -0.148 | -19.098 | 30.897 |
| GBPUSD | 120 | 0.367 | 0.001 | 0.123 | 11.291 |
| GER40 | 62 | 0.323 | -0.121 | -7.513 | 12.648 |
| JPN225 | 39 | 0.513 | 0.397 | 15.487 | 7.203 |
| NAS100 | 36 | 0.528 | 0.287 | 10.342 | 3.652 |
| SPX500 | 43 | 0.442 | 0.133 | 5.700 | 7.156 |
| UK100 | 56 | 0.411 | 0.137 | 7.645 | 11.113 |
| US30 | 43 | 0.419 | 0.116 | 4.999 | 4.939 |
| USDCAD | 107 | 0.393 | 0.063 | 6.782 | 9.549 |
| USDCHF | 123 | 0.423 | 0.083 | 10.168 | 30.088 |
| USDJPY | 122 | 0.402 | 0.051 | 6.161 | 10.680 |

## By year

| year | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| 2024 | 411 | 0.399 | 0.069 | 28.399 | 27.754 |
| 2025 | 479 | 0.405 | 0.072 | 34.414 | 19.652 |
| 2026 | 472 | 0.350 | -0.080 | -37.991 | 72.901 |

## By direction

| direction | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| long | 850 | 0.395 | 0.031 | 26.163 | 40.296 |
| short | 512 | 0.365 | -0.003 | -1.341 | 62.062 |

## By exit reason

| exit_reason | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| open_at_end | 8 | 0.500 | 0.299 | 2.390 | 0.938 |
| stop | 785 | 0.000 | -1.024 | -803.7 | 803.7 |
| target | 367 | 1.000 | 1.989 | 729.9 | 0.000 |
| time | 202 | 0.752 | 0.476 | 96.232 | 2.610 |

## By entry hour (UTC)

| entry_hour_utc | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| 0 | 99 | 0.293 | -0.185 | -18.347 | 24.448 |
| 4 | 246 | 0.415 | 0.120 | 29.552 | 18.092 |
| 8 | 224 | 0.335 | -0.114 | -25.440 | 34.505 |
| 12 | 265 | 0.400 | 0.092 | 24.453 | 17.311 |
| 16 | 400 | 0.408 | 0.065 | 25.936 | 25.165 |
| 20 | 128 | 0.375 | -0.089 | -11.333 | 19.085 |

## Monte Carlo (1000 runs)

| | p50 | p95 |
|---|---|---|
| Max drawdown, shuffled order (R) | 45.7 | 70.7 |
| Max drawdown, bootstrap (R) | 47.1 | 92.2 |

Bootstrap total R: p5 -55.1, p50 +23.6, p95 +109.0. Probability the edge is actually negative: **30%**.

---

_Backtests use mid/bid prices from free feeds, one position per instrument, no overnight financing, no margin limits. They are research, not a forecast and not advice._