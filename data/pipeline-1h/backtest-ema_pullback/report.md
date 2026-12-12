# ema_pullback 1h

**Parameters:** ema_fast=20, ema_mid=50, ema_slow=200, pullback_bars=3, rsi_max=70, sl_atr_buffer=0.5, rr=2.0, max_bars=48

**Costs modelled:** spread per instrument (config), slippage 0.2 pips/pts per side, commission 0.0 GBP/round trip, same-bar SL+TP → pessimistic.  
**Sizing:** 1.0% of GBP 10,000 per trade, fixed.

## Headline

| Metric | Value |
|---|---|
| Trades | 5,045 |
| Win rate | 35.1% |
| Expectancy (R) | -0.094 |
| Profit factor | 0.854 |
| Payoff ratio | 1.580 |
| Total R | -476.0 |
| Return % | -476.0 |
| Max drawdown (R) | 500.9 |
| Max drawdown % | 500.9 |
| Sharpe (daily) | -2.287 |
| t-stat of mean R | -5.145 |
| Avg bars held | 20.161 |
| Max consecutive losses | 26 |
| Trades / month | 143.4 |
| First trade | 2024-01-05 |
| Last trade | 2026-12-11 |

> Return below -100%: with fixed-size risk this strategy would have emptied the account. Read the R figures; the % is just arithmetic.

![equity](equity.png)

![R distribution](r_distribution.png)

## By instrument

| instrument | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| AUDUSD | 498 | 0.351 | -0.085 | -42.403 | 57.774 |
| EURGBP | 464 | 0.300 | -0.245 | -113.7 | 119.1 |
| EURJPY | 458 | 0.349 | -0.096 | -43.927 | 48.391 |
| EURUSD | 485 | 0.369 | -0.029 | -13.933 | 32.706 |
| GBPJPY | 464 | 0.336 | -0.117 | -54.119 | 67.077 |
| GBPUSD | 483 | 0.344 | -0.127 | -61.507 | 68.902 |
| GER40 | 169 | 0.349 | -0.063 | -10.618 | 21.563 |
| JPN225 | 116 | 0.431 | 0.178 | 20.702 | 8.131 |
| NAS100 | 127 | 0.386 | -0.034 | -4.326 | 12.906 |
| SPX500 | 135 | 0.393 | 0.001 | 0.096 | 14.393 |
| UK100 | 191 | 0.351 | -0.015 | -2.798 | 20.425 |
| US30 | 133 | 0.338 | -0.123 | -16.302 | 21.690 |
| USDCAD | 413 | 0.397 | -0.003 | -1.215 | 44.377 |
| USDCHF | 458 | 0.325 | -0.192 | -87.888 | 95.481 |
| USDJPY | 451 | 0.353 | -0.098 | -44.091 | 52.370 |

## By year

| year | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| 2024 | 1,675 | 0.355 | -0.091 | -151.7 | 191.3 |
| 2025 | 1,715 | 0.341 | -0.103 | -177.3 | 180.6 |
| 2026 | 1,655 | 0.358 | -0.089 | -147.1 | 197.3 |

## By direction

| direction | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| long | 2,879 | 0.365 | -0.068 | -194.8 | 204.1 |
| short | 2,166 | 0.332 | -0.130 | -281.2 | 329.2 |

## By exit reason

| exit_reason | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| open_at_end | 10 | 0.700 | 0.386 | 3.856 | 0.613 |
| stop | 3,032 | 0.000 | -1.049 | -3,180.9 | 3,180.9 |
| target | 1,196 | 1.000 | 1.987 | 2,376.3 | 0.000 |
| time | 807 | 0.703 | 0.402 | 324.8 | 2.335 |

## By entry hour (UTC)

| entry_hour_utc | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| 0 | 146 | 0.356 | -0.016 | -2.362 | 17.397 |
| 1 | 280 | 0.414 | 0.086 | 24.056 | 14.469 |
| 2 | 169 | 0.337 | -0.106 | -17.937 | 32.832 |
| 3 | 145 | 0.297 | -0.240 | -34.757 | 34.757 |
| 4 | 147 | 0.299 | -0.186 | -27.298 | 34.222 |
| 5 | 130 | 0.392 | 0.089 | 11.610 | 10.946 |
| 6 | 161 | 0.311 | -0.153 | -24.648 | 37.628 |
| 7 | 219 | 0.347 | -0.028 | -6.126 | 20.617 |
| 8 | 363 | 0.314 | -0.174 | -63.259 | 70.819 |
| 9 | 281 | 0.288 | -0.262 | -73.652 | 78.192 |
| 10 | 229 | 0.380 | -0.010 | -2.402 | 18.489 |
| 11 | 193 | 0.321 | -0.139 | -26.879 | 41.899 |
| 12 | 234 | 0.359 | -0.087 | -20.360 | 23.510 |
| 13 | 319 | 0.423 | 0.031 | 9.890 | 28.126 |
| 14 | 399 | 0.358 | -0.111 | -44.394 | 57.210 |
| 15 | 426 | 0.380 | -0.066 | -28.020 | 51.804 |
| 16 | 295 | 0.414 | 0.009 | 2.763 | 33.624 |
| 17 | 196 | 0.367 | -0.105 | -20.587 | 28.407 |
| 18 | 187 | 0.342 | -0.069 | -12.976 | 34.595 |
| 19 | 181 | 0.309 | -0.172 | -31.152 | 40.349 |
| 20 | 140 | 0.307 | -0.227 | -31.831 | 50.425 |
| 21 | 101 | 0.238 | -0.391 | -39.523 | 41.391 |
| 22 | 49 | 0.327 | -0.108 | -5.309 | 12.026 |
| 23 | 55 | 0.291 | -0.198 | -10.868 | 17.618 |

## Monte Carlo (1000 runs)

| | p50 | p95 |
|---|---|---|
| Max drawdown, shuffled order (R) | 490.2 | 517.6 |
| Max drawdown, bootstrap (R) | 493.3 | 643.5 |

Bootstrap total R: p5 -625.5, p50 -476.9, p95 -327.5. Probability the edge is actually negative: **100%**.

---

_Backtests use mid/bid prices from free feeds, one position per instrument, no overnight financing, no margin limits. They are research, not a forecast and not advice._