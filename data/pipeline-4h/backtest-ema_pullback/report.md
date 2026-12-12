# ema_pullback 4h

**Parameters:** ema_fast=20, ema_mid=50, ema_slow=200, pullback_bars=3, rsi_max=70, sl_atr_buffer=0.5, rr=2.0, max_bars=48

**Costs modelled:** spread per instrument (config), slippage 0.2 pips/pts per side, commission 0.0 GBP/round trip, same-bar SL+TP → pessimistic.  
**Sizing:** 1.0% of GBP 10,000 per trade, fixed.

## Headline

| Metric | Value |
|---|---|
| Trades | 1,357 |
| Win rate | 38.4% |
| Expectancy (R) | 0.015 |
| Profit factor | 1.025 |
| Payoff ratio | 1.645 |
| Total R | 20.816 |
| Return % | 20.816 |
| Max drawdown (R) | 72.901 |
| Max drawdown % | 72.901 |
| Sharpe (daily) | 0.232 |
| t-stat of mean R | 0.424 |
| Avg bars held | 19.388 |
| Max consecutive losses | 14 |
| Trades / month | 40.378 |
| First trade | 2024-02-22 |
| Last trade | 2026-12-11 |

![equity](equity.png)

![R distribution](r_distribution.png)

## By instrument

| instrument | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| AUDUSD | 112 | 0.375 | -0.024 | -2.737 | 19.691 |
| EURGBP | 109 | 0.321 | -0.164 | -17.894 | 20.141 |
| EURJPY | 130 | 0.346 | -0.044 | -5.703 | 20.929 |
| EURUSD | 129 | 0.395 | 0.067 | 8.695 | 16.053 |
| GBPJPY | 129 | 0.326 | -0.160 | -20.676 | 30.897 |
| GBPUSD | 120 | 0.358 | -0.016 | -1.927 | 11.291 |
| GER40 | 62 | 0.323 | -0.121 | -7.513 | 12.648 |
| JPN225 | 39 | 0.513 | 0.387 | 15.099 | 7.203 |
| NAS100 | 36 | 0.556 | 0.333 | 11.981 | 3.652 |
| SPX500 | 43 | 0.442 | 0.155 | 6.663 | 7.156 |
| UK100 | 56 | 0.411 | 0.137 | 7.645 | 11.113 |
| US30 | 43 | 0.419 | 0.115 | 4.925 | 4.939 |
| USDCAD | 106 | 0.396 | 0.058 | 6.151 | 9.549 |
| USDCHF | 123 | 0.423 | 0.077 | 9.490 | 30.088 |
| USDJPY | 120 | 0.408 | 0.055 | 6.618 | 10.680 |

## By year

| year | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| 2024 | 411 | 0.399 | 0.069 | 28.399 | 26.742 |
| 2025 | 479 | 0.405 | 0.072 | 34.414 | 19.652 |
| 2026 | 467 | 0.349 | -0.090 | -41.996 | 72.901 |

## By direction

| direction | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| long | 847 | 0.397 | 0.030 | 25.311 | 40.296 |
| short | 510 | 0.363 | -0.009 | -4.495 | 62.062 |

## By exit reason

| exit_reason | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| open_at_end | 13 | 0.692 | 0.535 | 6.958 | 0.174 |
| stop | 782 | 0.000 | -1.024 | -800.7 | 800.7 |
| target | 362 | 1.000 | 1.989 | 720.0 | 0.000 |
| time | 200 | 0.750 | 0.473 | 94.575 | 2.610 |

## By entry hour (UTC)

| entry_hour_utc | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| 0 | 98 | 0.296 | -0.186 | -18.226 | 24.448 |
| 4 | 246 | 0.415 | 0.119 | 29.165 | 18.092 |
| 8 | 223 | 0.336 | -0.110 | -24.427 | 33.492 |
| 12 | 264 | 0.398 | 0.090 | 23.880 | 17.311 |
| 16 | 398 | 0.412 | 0.063 | 24.919 | 25.971 |
| 20 | 128 | 0.359 | -0.113 | -14.494 | 19.085 |

## Monte Carlo (1000 runs)

| | p50 | p95 |
|---|---|---|
| Max drawdown, shuffled order (R) | 46.1 | 71.0 |
| Max drawdown, bootstrap (R) | 47.3 | 97.9 |

Bootstrap total R: p5 -63.0, p50 +21.0, p95 +102.1. Probability the edge is actually negative: **33%**.

---

_Backtests use mid/bid prices from free feeds, one position per instrument, no overnight financing, no margin limits. They are research, not a forecast and not advice._