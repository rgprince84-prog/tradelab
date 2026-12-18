# ema_pullback 1h

**Parameters:** ema_fast=20, ema_mid=50, ema_slow=200, pullback_bars=3, rsi_max=70, sl_atr_buffer=0.5, rr=2.0, max_bars=48

**Costs modelled:** spread per instrument (config), slippage 0.2 pips/pts per side, commission 0.0 GBP/round trip, same-bar SL+TP → pessimistic.  
**Sizing:** 1.0% of GBP 10,000 per trade, fixed.

## Headline

| Metric | Value |
|---|---|
| Trades | 5,083 |
| Win rate | 35.2% |
| Expectancy (R) | -0.091 |
| Profit factor | 0.859 |
| Payoff ratio | 1.580 |
| Total R | -462.9 |
| Return % | -462.9 |
| Max drawdown (R) | 500.9 |
| Max drawdown % | 500.9 |
| Sharpe (daily) | -2.193 |
| t-stat of mean R | -4.979 |
| Avg bars held | 20.154 |
| Max consecutive losses | 26 |
| Trades / month | 143.5 |
| First trade | 2024-01-05 |
| Last trade | 2026-12-18 |

> Return below -100%: with fixed-size risk this strategy would have emptied the account. Read the R figures; the % is just arithmetic.

![equity](equity.png)

![R distribution](r_distribution.png)

## By instrument

| instrument | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| AUDUSD | 500 | 0.354 | -0.078 | -38.965 | 57.774 |
| EURGBP | 468 | 0.301 | -0.241 | -112.8 | 119.1 |
| EURJPY | 462 | 0.353 | -0.087 | -40.029 | 48.391 |
| EURUSD | 489 | 0.370 | -0.022 | -10.520 | 32.706 |
| GBPJPY | 470 | 0.336 | -0.114 | -53.361 | 67.077 |
| GBPUSD | 487 | 0.345 | -0.123 | -60.089 | 68.902 |
| GER40 | 171 | 0.351 | -0.056 | -9.629 | 21.563 |
| JPN225 | 117 | 0.427 | 0.164 | 19.159 | 8.131 |
| NAS100 | 128 | 0.383 | -0.039 | -4.960 | 12.906 |
| SPX500 | 136 | 0.390 | -0.007 | -0.908 | 14.393 |
| UK100 | 191 | 0.351 | -0.015 | -2.798 | 20.425 |
| US30 | 133 | 0.338 | -0.126 | -16.824 | 21.690 |
| USDCAD | 416 | 0.399 | -0.002 | -0.917 | 44.377 |
| USDCHF | 461 | 0.328 | -0.189 | -87.141 | 95.481 |
| USDJPY | 454 | 0.355 | -0.095 | -43.130 | 52.370 |

## By year

| year | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| 2024 | 1,675 | 0.355 | -0.091 | -151.7 | 191.3 |
| 2025 | 1,715 | 0.341 | -0.103 | -177.3 | 180.6 |
| 2026 | 1,693 | 0.361 | -0.079 | -133.9 | 197.3 |

## By direction

| direction | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| long | 2,892 | 0.366 | -0.066 | -191.0 | 203.0 |
| short | 2,191 | 0.334 | -0.124 | -271.9 | 329.2 |

## By exit reason

| exit_reason | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| open_at_end | 5 | 0.800 | 0.165 | 0.824 | 0.103 |
| stop | 3,052 | 0.000 | -1.049 | -3,201.6 | 3,201.6 |
| target | 1,210 | 1.000 | 1.987 | 2,404.1 | 0.000 |
| time | 816 | 0.706 | 0.409 | 333.8 | 2.335 |

## By entry hour (UTC)

| entry_hour_utc | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| 0 | 146 | 0.356 | -0.016 | -2.362 | 17.397 |
| 1 | 282 | 0.415 | 0.090 | 25.255 | 14.469 |
| 2 | 171 | 0.333 | -0.117 | -19.998 | 32.832 |
| 3 | 146 | 0.301 | -0.225 | -32.782 | 34.757 |
| 4 | 147 | 0.299 | -0.183 | -26.866 | 34.222 |
| 5 | 131 | 0.389 | 0.080 | 10.537 | 10.946 |
| 6 | 161 | 0.311 | -0.156 | -25.186 | 37.628 |
| 7 | 221 | 0.344 | -0.037 | -8.257 | 20.617 |
| 8 | 367 | 0.319 | -0.164 | -60.330 | 70.819 |
| 9 | 284 | 0.296 | -0.244 | -69.333 | 78.192 |
| 10 | 229 | 0.380 | -0.010 | -2.402 | 18.489 |
| 11 | 194 | 0.325 | -0.128 | -24.884 | 42.003 |
| 12 | 239 | 0.360 | -0.082 | -19.516 | 23.510 |
| 13 | 320 | 0.425 | 0.032 | 10.241 | 28.126 |
| 14 | 400 | 0.360 | -0.106 | -42.584 | 57.210 |
| 15 | 429 | 0.382 | -0.063 | -26.877 | 51.804 |
| 16 | 298 | 0.413 | 0.004 | 1.090 | 33.624 |
| 17 | 197 | 0.365 | -0.110 | -21.591 | 28.771 |
| 18 | 188 | 0.340 | -0.075 | -14.022 | 34.595 |
| 19 | 181 | 0.309 | -0.172 | -31.152 | 40.349 |
| 20 | 140 | 0.307 | -0.227 | -31.831 | 50.425 |
| 21 | 103 | 0.252 | -0.346 | -35.595 | 41.391 |
| 22 | 51 | 0.333 | -0.068 | -3.469 | 12.026 |
| 23 | 58 | 0.293 | -0.189 | -10.977 | 17.618 |

## Monte Carlo (1000 runs)

| | p50 | p95 |
|---|---|---|
| Max drawdown, shuffled order (R) | 477.3 | 502.8 |
| Max drawdown, bootstrap (R) | 489.4 | 633.5 |

Bootstrap total R: p5 -617.9, p50 -467.6, p95 -304.3. Probability the edge is actually negative: **100%**.

---

_Backtests use mid/bid prices from free feeds, one position per instrument, no overnight financing, no margin limits. They are research, not a forecast and not advice._