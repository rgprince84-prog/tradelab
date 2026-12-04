# donchian_breakout 1h

**Parameters:** lookback=20, adx_min=20, sl_atr=2.0, trail_atr=2.0, rr=None, max_bars=200

**Costs modelled:** spread per instrument (config), slippage 0.2 pips/pts per side, commission 0.0 GBP/round trip, same-bar SL+TP → pessimistic.  
**Sizing:** 1.0% of GBP 10,000 per trade, fixed.

## Headline

| Metric | Value |
|---|---|
| Trades | 4,802 |
| Win rate | 32.4% |
| Expectancy (R) | -0.097 |
| Profit factor | 0.812 |
| Payoff ratio | 1.690 |
| Total R | -464.0 |
| Return % | -464.0 |
| Max drawdown (R) | 498.1 |
| Max drawdown % | 498.1 |
| Sharpe (daily) | -2.252 |
| t-stat of mean R | -5.380 |
| Avg bars held | 13.697 |
| Max consecutive losses | 31 |
| Trades / month | 137.0 |
| First trade | 2024-01-02 |
| Last trade | 2026-12-04 |

> Return below -100%: with fixed-size risk this strategy would have emptied the account. Read the R figures; the % is just arithmetic.

![equity](equity.png)

![R distribution](r_distribution.png)

## By instrument

| instrument | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| AUDUSD | 445 | 0.297 | -0.144 | -63.971 | 82.545 |
| EURGBP | 400 | 0.280 | -0.307 | -122.9 | 122.9 |
| EURJPY | 410 | 0.334 | -0.109 | -44.494 | 47.880 |
| EURUSD | 458 | 0.334 | -0.098 | -45.069 | 54.076 |
| GBPJPY | 421 | 0.330 | -0.108 | -45.619 | 47.844 |
| GBPUSD | 480 | 0.325 | -0.082 | -39.392 | 46.522 |
| GER40 | 181 | 0.359 | 0.033 | 6.047 | 23.217 |
| JPN225 | 162 | 0.352 | 0.157 | 25.388 | 8.683 |
| NAS100 | 156 | 0.340 | 0.021 | 3.207 | 15.009 |
| SPX500 | 157 | 0.344 | -0.201 | -31.495 | 33.834 |
| UK100 | 183 | 0.322 | 0.068 | 12.530 | 19.944 |
| US30 | 153 | 0.340 | -0.036 | -5.501 | 26.790 |
| USDCAD | 336 | 0.336 | -0.093 | -31.394 | 38.895 |
| USDCHF | 421 | 0.309 | -0.159 | -66.932 | 72.741 |
| USDJPY | 439 | 0.333 | -0.033 | -14.447 | 23.612 |

## By year

| year | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| 2024 | 1,556 | 0.319 | -0.087 | -135.0 | 138.5 |
| 2025 | 1,697 | 0.329 | -0.121 | -205.5 | 215.9 |
| 2026 | 1,549 | 0.325 | -0.080 | -123.5 | 188.1 |

## By direction

| direction | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| long | 2,455 | 0.335 | -0.070 | -171.2 | 188.7 |
| short | 2,347 | 0.313 | -0.125 | -292.8 | 322.4 |

## By exit reason

| exit_reason | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| open_at_end | 9 | 0.556 | 0.731 | 6.580 | 1.285 |
| stop | 1,180 | 0.000 | -1.045 | -1,232.7 | 1,232.7 |
| time | 5 | 1.000 | 3.124 | 15.622 | 0.000 |
| trail_stop | 3,608 | 0.429 | 0.207 | 746.5 | 23.332 |

## By entry hour (UTC)

| entry_hour_utc | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| 0 | 109 | 0.339 | -0.112 | -12.209 | 17.426 |
| 1 | 266 | 0.395 | 0.064 | 17.041 | 15.451 |
| 2 | 131 | 0.359 | 0.072 | 9.401 | 14.856 |
| 3 | 99 | 0.253 | -0.104 | -10.321 | 19.232 |
| 4 | 107 | 0.336 | -0.067 | -7.132 | 21.864 |
| 5 | 104 | 0.202 | -0.460 | -47.800 | 50.476 |
| 6 | 113 | 0.354 | 0.033 | 3.686 | 12.930 |
| 7 | 161 | 0.335 | -0.091 | -14.622 | 25.355 |
| 8 | 323 | 0.334 | -0.040 | -12.805 | 35.676 |
| 9 | 274 | 0.336 | -0.075 | -20.437 | 42.144 |
| 10 | 217 | 0.295 | -0.203 | -44.066 | 44.256 |
| 11 | 187 | 0.321 | -0.155 | -29.000 | 39.948 |
| 12 | 211 | 0.256 | -0.235 | -49.501 | 64.261 |
| 13 | 405 | 0.304 | -0.146 | -59.062 | 70.462 |
| 14 | 512 | 0.328 | -0.042 | -21.353 | 49.609 |
| 15 | 479 | 0.363 | -0.066 | -31.695 | 52.791 |
| 16 | 273 | 0.348 | -0.046 | -12.483 | 27.199 |
| 17 | 198 | 0.359 | 0.058 | 11.450 | 24.601 |
| 18 | 164 | 0.274 | -0.157 | -25.679 | 41.385 |
| 19 | 218 | 0.252 | -0.288 | -62.762 | 66.198 |
| 20 | 103 | 0.340 | -0.089 | -9.174 | 12.636 |
| 21 | 69 | 0.304 | -0.291 | -20.110 | 20.110 |
| 22 | 42 | 0.357 | -0.165 | -6.932 | 10.454 |
| 23 | 37 | 0.351 | -0.228 | -8.449 | 10.113 |

## Monte Carlo (1000 runs)

| | p50 | p95 |
|---|---|---|
| Max drawdown, shuffled order (R) | 476.8 | 503.8 |
| Max drawdown, bootstrap (R) | 483.4 | 620.8 |

Bootstrap total R: p5 -608.0, p50 -467.7, p95 -317.6. Probability the edge is actually negative: **100%**.

---

_Backtests use mid/bid prices from free feeds, one position per instrument, no overnight financing, no margin limits. They are research, not a forecast and not advice._