# ema_pullback 4h

**Parameters:** ema_fast=20, ema_mid=50, ema_slow=200, pullback_bars=3, rsi_max=70, sl_atr_buffer=0.5, rr=2.0, max_bars=48

**Costs modelled:** spread per instrument (config), slippage 0.2 pips/pts per side, commission 0.0 GBP/round trip, same-bar SL+TP → pessimistic.  
**Sizing:** 1.0% of GBP 10,000 per trade, fixed.

## Headline

| Metric | Value |
|---|---|
| Trades | 1,380 |
| Win rate | 38.6% |
| Expectancy (R) | 0.022 |
| Profit factor | 1.036 |
| Payoff ratio | 1.646 |
| Total R | 29.970 |
| Return % | 29.970 |
| Max drawdown (R) | 72.900 |
| Max drawdown % | 72.900 |
| Sharpe (daily) | 0.314 |
| t-stat of mean R | 0.605 |
| Avg bars held | 19.496 |
| Max consecutive losses | 14 |
| Trades / month | 40.237 |
| First trade | 2024-02-22 |
| Last trade | 2027-01-01 |

![equity](equity.png)

![R distribution](r_distribution.png)

## By instrument

| instrument | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| AUDUSD | 114 | 0.377 | -0.027 | -3.054 | 19.691 |
| EURGBP | 110 | 0.327 | -0.167 | -18.424 | 20.863 |
| EURJPY | 132 | 0.348 | -0.035 | -4.655 | 20.929 |
| EURUSD | 130 | 0.408 | 0.093 | 12.060 | 16.053 |
| GBPJPY | 131 | 0.328 | -0.149 | -19.572 | 30.897 |
| GBPUSD | 124 | 0.363 | 0.000 | 0.013 | 11.291 |
| GER40 | 62 | 0.323 | -0.121 | -7.513 | 12.648 |
| JPN225 | 39 | 0.513 | 0.397 | 15.487 | 7.203 |
| NAS100 | 37 | 0.514 | 0.268 | 9.913 | 3.652 |
| SPX500 | 44 | 0.432 | 0.125 | 5.495 | 7.156 |
| UK100 | 57 | 0.421 | 0.169 | 9.638 | 11.113 |
| US30 | 44 | 0.409 | 0.110 | 4.837 | 4.939 |
| USDCAD | 109 | 0.394 | 0.063 | 6.846 | 9.549 |
| USDCHF | 124 | 0.427 | 0.095 | 11.736 | 30.088 |
| USDJPY | 123 | 0.415 | 0.058 | 7.165 | 10.680 |

## By year

| year | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| 2024 | 411 | 0.399 | 0.069 | 28.399 | 26.742 |
| 2025 | 479 | 0.405 | 0.072 | 34.414 | 19.652 |
| 2026 | 484 | 0.351 | -0.076 | -37.021 | 72.900 |
| 2027 | 6 | 0.833 | 0.696 | 4.179 | 0.057 |

## By direction

| direction | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| long | 855 | 0.399 | 0.036 | 30.793 | 40.392 |
| short | 525 | 0.366 | -0.002 | -0.823 | 62.062 |

## By exit reason

| exit_reason | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| open_at_end | 9 | 0.556 | 0.396 | 3.566 | 0.613 |
| stop | 792 | 0.000 | -1.024 | -810.9 | 810.9 |
| target | 371 | 1.000 | 1.989 | 737.9 | 0.000 |
| time | 208 | 0.755 | 0.478 | 99.373 | 2.610 |

## By entry hour (UTC)

| entry_hour_utc | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| 0 | 99 | 0.293 | -0.194 | -19.246 | 24.448 |
| 4 | 250 | 0.416 | 0.126 | 31.485 | 18.092 |
| 8 | 229 | 0.341 | -0.102 | -23.326 | 36.541 |
| 12 | 265 | 0.396 | 0.089 | 23.701 | 17.311 |
| 16 | 405 | 0.410 | 0.066 | 26.556 | 25.001 |
| 20 | 132 | 0.386 | -0.070 | -9.200 | 19.085 |

## Monte Carlo (1000 runs)

| | p50 | p95 |
|---|---|---|
| Max drawdown, shuffled order (R) | 44.2 | 69.8 |
| Max drawdown, bootstrap (R) | 45.5 | 90.0 |

Bootstrap total R: p5 -47.3, p50 +31.1, p95 +112.2. Probability the edge is actually negative: **27%**.

---

_Backtests use mid/bid prices from free feeds, one position per instrument, no overnight financing, no margin limits. They are research, not a forecast and not advice._