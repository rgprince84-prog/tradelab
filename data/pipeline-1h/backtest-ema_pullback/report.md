# ema_pullback 1h

**Parameters:** ema_fast=20, ema_mid=50, ema_slow=200, pullback_bars=3, rsi_max=70, sl_atr_buffer=0.5, rr=2.0, max_bars=48

**Costs modelled:** spread per instrument (config), slippage 0.2 pips/pts per side, commission 0.0 GBP/round trip, same-bar SL+TP → pessimistic.  
**Sizing:** 1.0% of GBP 10,000 per trade, fixed.

## Headline

| Metric | Value |
|---|---|
| Trades | 5,012 |
| Win rate | 35.1% |
| Expectancy (R) | -0.094 |
| Profit factor | 0.854 |
| Payoff ratio | 1.581 |
| Total R | -472.5 |
| Return % | -472.5 |
| Max drawdown (R) | 504.8 |
| Max drawdown % | 504.8 |
| Sharpe (daily) | -2.276 |
| t-stat of mean R | -5.122 |
| Avg bars held | 20.148 |
| Max consecutive losses | 27 |
| Trades / month | 143.4 |
| First trade | 2024-01-05 |
| Last trade | 2026-12-04 |

> Return below -100%: with fixed-size risk this strategy would have emptied the account. Read the R figures; the % is just arithmetic.

![equity](equity.png)

![R distribution](r_distribution.png)

## By instrument

| instrument | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| AUDUSD | 493 | 0.351 | -0.087 | -42.740 | 57.776 |
| EURGBP | 461 | 0.306 | -0.233 | -107.3 | 119.1 |
| EURJPY | 455 | 0.352 | -0.092 | -41.721 | 50.280 |
| EURUSD | 483 | 0.366 | -0.035 | -16.970 | 34.314 |
| GBPJPY | 462 | 0.338 | -0.112 | -51.615 | 67.080 |
| GBPUSD | 479 | 0.342 | -0.129 | -61.881 | 69.343 |
| GER40 | 167 | 0.353 | -0.052 | -8.609 | 21.563 |
| JPN225 | 116 | 0.422 | 0.165 | 19.088 | 8.131 |
| NAS100 | 127 | 0.386 | -0.040 | -5.031 | 12.900 |
| SPX500 | 135 | 0.393 | -0.013 | -1.770 | 14.393 |
| UK100 | 189 | 0.354 | -0.004 | -0.778 | 20.425 |
| US30 | 132 | 0.326 | -0.145 | -19.161 | 21.888 |
| USDCAD | 408 | 0.400 | 0.001 | 0.428 | 44.377 |
| USDCHF | 456 | 0.322 | -0.194 | -88.518 | 95.486 |
| USDJPY | 449 | 0.350 | -0.102 | -45.838 | 52.372 |

## By year

| year | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| 2024 | 1,675 | 0.355 | -0.091 | -151.7 | 192.2 |
| 2025 | 1,715 | 0.341 | -0.103 | -177.3 | 180.6 |
| 2026 | 1,622 | 0.358 | -0.088 | -143.5 | 200.2 |

## By direction

| direction | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| long | 2,866 | 0.365 | -0.067 | -193.4 | 204.8 |
| short | 2,146 | 0.332 | -0.130 | -279.1 | 329.2 |

## By exit reason

| exit_reason | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| open_at_end | 9 | 0.333 | -0.142 | -1.276 | 1.276 |
| stop | 3,010 | 0.000 | -1.050 | -3,159.4 | 3,159.4 |
| target | 1,189 | 1.000 | 1.987 | 2,362.4 | 0.000 |
| time | 804 | 0.704 | 0.405 | 325.8 | 2.335 |

## By entry hour (UTC)

| entry_hour_utc | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| 0 | 147 | 0.354 | -0.023 | -3.405 | 17.397 |
| 1 | 278 | 0.417 | 0.094 | 26.132 | 14.469 |
| 2 | 168 | 0.333 | -0.118 | -19.908 | 32.832 |
| 3 | 143 | 0.301 | -0.229 | -32.683 | 32.683 |
| 4 | 147 | 0.299 | -0.176 | -25.844 | 34.222 |
| 5 | 130 | 0.392 | 0.089 | 11.610 | 10.946 |
| 6 | 160 | 0.300 | -0.176 | -28.240 | 37.772 |
| 7 | 218 | 0.349 | -0.023 | -5.090 | 20.617 |
| 8 | 359 | 0.312 | -0.181 | -65.099 | 70.818 |
| 9 | 276 | 0.286 | -0.266 | -73.428 | 78.196 |
| 10 | 225 | 0.387 | 0.007 | 1.635 | 18.489 |
| 11 | 193 | 0.326 | -0.126 | -24.230 | 40.263 |
| 12 | 233 | 0.356 | -0.096 | -22.276 | 26.495 |
| 13 | 318 | 0.428 | 0.038 | 11.960 | 28.125 |
| 14 | 397 | 0.355 | -0.114 | -45.421 | 57.210 |
| 15 | 422 | 0.377 | -0.078 | -32.714 | 53.848 |
| 16 | 293 | 0.416 | 0.010 | 2.784 | 35.788 |
| 17 | 196 | 0.372 | -0.092 | -18.020 | 27.578 |
| 18 | 185 | 0.341 | -0.066 | -12.275 | 35.327 |
| 19 | 182 | 0.313 | -0.160 | -29.205 | 40.349 |
| 20 | 140 | 0.300 | -0.243 | -34.035 | 50.434 |
| 21 | 99 | 0.242 | -0.370 | -36.587 | 40.376 |
| 22 | 49 | 0.327 | -0.108 | -5.309 | 12.026 |
| 23 | 54 | 0.278 | -0.237 | -12.808 | 17.618 |

## Monte Carlo (1000 runs)

| | p50 | p95 |
|---|---|---|
| Max drawdown, shuffled order (R) | 486.1 | 513.0 |
| Max drawdown, bootstrap (R) | 489.9 | 633.6 |

Bootstrap total R: p5 -619.1, p50 -473.4, p95 -321.5. Probability the edge is actually negative: **100%**.

---

_Backtests use mid/bid prices from free feeds, one position per instrument, no overnight financing, no margin limits. They are research, not a forecast and not advice._