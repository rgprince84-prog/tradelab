# ema_pullback 1h

**Parameters:** ema_fast=20, ema_mid=50, ema_slow=200, pullback_bars=3, rsi_max=70, sl_atr_buffer=0.5, rr=2.0, max_bars=48

**Costs modelled:** spread per instrument (config), slippage 0.2 pips/pts per side, commission 0.0 GBP/round trip, same-bar SL+TP → pessimistic.  
**Sizing:** 1.0% of GBP 10,000 per trade, fixed.

## Headline

| Metric | Value |
|---|---|
| Trades | 5,108 |
| Win rate | 35.1% |
| Expectancy (R) | -0.093 |
| Profit factor | 0.857 |
| Payoff ratio | 1.581 |
| Total R | -473.0 |
| Return % | -473.0 |
| Max drawdown (R) | 504.3 |
| Max drawdown % | 504.3 |
| Sharpe (daily) | -2.219 |
| t-stat of mean R | -5.076 |
| Avg bars held | 20.163 |
| Max consecutive losses | 27 |
| Trades / month | 143.3 |
| First trade | 2024-01-05 |
| Last trade | 2026-12-25 |

> Return below -100%: with fixed-size risk this strategy would have emptied the account. Read the R figures; the % is just arithmetic.

![equity](equity.png)

![R distribution](r_distribution.png)

## By instrument

| instrument | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| AUDUSD | 503 | 0.354 | -0.076 | -38.160 | 57.776 |
| EURGBP | 472 | 0.301 | -0.241 | -113.9 | 119.1 |
| EURJPY | 466 | 0.352 | -0.093 | -43.443 | 50.280 |
| EURUSD | 494 | 0.368 | -0.030 | -14.709 | 34.314 |
| GBPJPY | 472 | 0.335 | -0.118 | -55.736 | 67.080 |
| GBPUSD | 489 | 0.344 | -0.122 | -59.864 | 69.343 |
| GER40 | 171 | 0.351 | -0.056 | -9.629 | 21.563 |
| JPN225 | 118 | 0.424 | 0.154 | 18.145 | 8.131 |
| NAS100 | 129 | 0.388 | -0.029 | -3.793 | 12.900 |
| SPX500 | 136 | 0.390 | -0.007 | -0.908 | 14.393 |
| UK100 | 191 | 0.351 | -0.015 | -2.799 | 20.425 |
| US30 | 133 | 0.338 | -0.128 | -16.959 | 21.689 |
| USDCAD | 416 | 0.401 | 0.002 | 0.902 | 44.377 |
| USDCHF | 462 | 0.325 | -0.194 | -89.591 | 95.486 |
| USDJPY | 456 | 0.353 | -0.093 | -42.593 | 52.372 |

## By year

| year | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| 2024 | 1,675 | 0.355 | -0.091 | -151.7 | 191.3 |
| 2025 | 1,715 | 0.341 | -0.103 | -177.3 | 180.6 |
| 2026 | 1,718 | 0.359 | -0.084 | -144.1 | 200.6 |

## By direction

| direction | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| long | 2,904 | 0.365 | -0.068 | -197.4 | 205.5 |
| short | 2,204 | 0.334 | -0.125 | -275.6 | 329.2 |

## By exit reason

| exit_reason | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| open_at_end | 3 | 0.333 | 0.059 | 0.176 | 0.985 |
| stop | 3,070 | 0.000 | -1.049 | -3,221.5 | 3,221.5 |
| target | 1,214 | 1.000 | 1.987 | 2,411.9 | 0.000 |
| time | 821 | 0.706 | 0.410 | 336.4 | 2.335 |

## By entry hour (UTC)

| entry_hour_utc | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| 0 | 147 | 0.354 | -0.023 | -3.405 | 17.397 |
| 1 | 284 | 0.412 | 0.082 | 23.293 | 14.469 |
| 2 | 171 | 0.333 | -0.117 | -19.998 | 32.832 |
| 3 | 147 | 0.306 | -0.210 | -30.815 | 33.719 |
| 4 | 149 | 0.302 | -0.174 | -25.998 | 34.222 |
| 5 | 132 | 0.386 | 0.072 | 9.490 | 10.946 |
| 6 | 162 | 0.309 | -0.162 | -26.200 | 37.627 |
| 7 | 221 | 0.344 | -0.037 | -8.257 | 20.617 |
| 8 | 371 | 0.318 | -0.161 | -59.828 | 70.818 |
| 9 | 286 | 0.290 | -0.251 | -71.666 | 78.196 |
| 10 | 231 | 0.377 | -0.019 | -4.497 | 18.489 |
| 11 | 197 | 0.325 | -0.129 | -25.342 | 40.263 |
| 12 | 238 | 0.357 | -0.090 | -21.474 | 26.495 |
| 13 | 320 | 0.422 | 0.028 | 8.849 | 27.115 |
| 14 | 400 | 0.358 | -0.107 | -42.842 | 57.210 |
| 15 | 429 | 0.380 | -0.068 | -29.060 | 53.848 |
| 16 | 298 | 0.413 | -0.000 | -0.118 | 35.788 |
| 17 | 203 | 0.384 | -0.072 | -14.590 | 27.942 |
| 18 | 188 | 0.340 | -0.082 | -15.454 | 35.533 |
| 19 | 183 | 0.311 | -0.165 | -30.246 | 40.349 |
| 20 | 140 | 0.307 | -0.227 | -31.840 | 50.434 |
| 21 | 102 | 0.255 | -0.339 | -34.579 | 40.376 |
| 22 | 51 | 0.333 | -0.087 | -4.418 | 12.026 |
| 23 | 58 | 0.276 | -0.242 | -14.023 | 17.618 |

## Monte Carlo (1000 runs)

| | p50 | p95 |
|---|---|---|
| Max drawdown, shuffled order (R) | 487.0 | 513.5 |
| Max drawdown, bootstrap (R) | 494.3 | 650.3 |

Bootstrap total R: p5 -638.7, p50 -474.8, p95 -319.8. Probability the edge is actually negative: **100%**.

---

_Backtests use mid/bid prices from free feeds, one position per instrument, no overnight financing, no margin limits. They are research, not a forecast and not advice._