# donchian_breakout 1h

**Parameters:** lookback=20, adx_min=20, sl_atr=2.0, trail_atr=2.0, rr=None, max_bars=200

**Costs modelled:** spread per instrument (config), slippage 0.2 pips/pts per side, commission 0.0 GBP/round trip, same-bar SL+TP → pessimistic.  
**Sizing:** 1.0% of GBP 10,000 per trade, fixed.

## Headline

| Metric | Value |
|---|---|
| Trades | 4,868 |
| Win rate | 32.7% |
| Expectancy (R) | -0.093 |
| Profit factor | 0.818 |
| Payoff ratio | 1.684 |
| Total R | -453.7 |
| Return % | -453.7 |
| Max drawdown (R) | 494.0 |
| Max drawdown % | 494.0 |
| Sharpe (daily) | -2.183 |
| t-stat of mean R | -5.237 |
| Avg bars held | 13.718 |
| Max consecutive losses | 29 |
| Trades / month | 137.1 |
| First trade | 2024-01-02 |
| Last trade | 2026-12-18 |

> Return below -100%: with fixed-size risk this strategy would have emptied the account. Read the R figures; the % is just arithmetic.

![equity](equity.png)

![R distribution](r_distribution.png)

## By instrument

| instrument | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| AUDUSD | 449 | 0.303 | -0.126 | -56.756 | 81.695 |
| EURGBP | 402 | 0.281 | -0.302 | -121.3 | 122.6 |
| EURJPY | 417 | 0.336 | -0.109 | -45.430 | 47.867 |
| EURUSD | 466 | 0.337 | -0.096 | -44.728 | 53.139 |
| GBPJPY | 427 | 0.335 | -0.102 | -43.738 | 47.840 |
| GBPUSD | 486 | 0.327 | -0.076 | -36.989 | 47.431 |
| GER40 | 183 | 0.361 | 0.029 | 5.394 | 23.215 |
| JPN225 | 165 | 0.352 | 0.143 | 23.594 | 11.461 |
| NAS100 | 159 | 0.340 | 0.018 | 2.925 | 15.489 |
| SPX500 | 159 | 0.352 | -0.166 | -26.415 | 31.637 |
| UK100 | 185 | 0.330 | 0.076 | 14.135 | 19.944 |
| US30 | 155 | 0.348 | -0.016 | -2.444 | 26.789 |
| USDCAD | 339 | 0.336 | -0.096 | -32.663 | 36.799 |
| USDCHF | 427 | 0.311 | -0.159 | -67.723 | 72.504 |
| USDJPY | 449 | 0.327 | -0.048 | -21.519 | 28.109 |

## By year

| year | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| 2024 | 1,556 | 0.319 | -0.087 | -135.0 | 139.4 |
| 2025 | 1,697 | 0.329 | -0.121 | -205.5 | 215.9 |
| 2026 | 1,615 | 0.332 | -0.070 | -113.2 | 183.2 |

## By direction

| direction | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| long | 2,483 | 0.337 | -0.068 | -169.0 | 185.2 |
| short | 2,385 | 0.316 | -0.119 | -284.7 | 321.2 |

## By exit reason

| exit_reason | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| open_at_end | 12 | 0.667 | 0.505 | 6.064 | 1.581 |
| stop | 1,194 | 0.000 | -1.044 | -1,247.0 | 1,247.0 |
| time | 5 | 1.000 | 3.124 | 15.622 | 0.000 |
| trail_stop | 3,657 | 0.432 | 0.211 | 771.6 | 23.474 |

## By entry hour (UTC)

| entry_hour_utc | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| 0 | 110 | 0.336 | -0.120 | -13.215 | 17.426 |
| 1 | 267 | 0.393 | 0.060 | 16.040 | 16.454 |
| 2 | 133 | 0.353 | 0.063 | 8.341 | 14.843 |
| 3 | 100 | 0.250 | -0.112 | -11.241 | 19.232 |
| 4 | 107 | 0.336 | -0.067 | -7.140 | 21.863 |
| 5 | 105 | 0.210 | -0.455 | -47.799 | 50.477 |
| 6 | 117 | 0.368 | 0.051 | 6.006 | 12.930 |
| 7 | 160 | 0.338 | -0.088 | -14.070 | 25.355 |
| 8 | 329 | 0.343 | -0.023 | -7.664 | 35.952 |
| 9 | 279 | 0.337 | -0.066 | -18.336 | 42.693 |
| 10 | 219 | 0.292 | -0.207 | -45.277 | 45.467 |
| 11 | 188 | 0.324 | -0.148 | -27.802 | 39.948 |
| 12 | 212 | 0.255 | -0.238 | -50.524 | 64.261 |
| 13 | 412 | 0.299 | -0.159 | -65.419 | 70.462 |
| 14 | 516 | 0.333 | -0.031 | -15.979 | 48.653 |
| 15 | 492 | 0.376 | -0.051 | -24.870 | 49.853 |
| 16 | 277 | 0.350 | -0.043 | -11.936 | 27.091 |
| 17 | 199 | 0.357 | 0.056 | 11.065 | 24.601 |
| 18 | 167 | 0.275 | -0.165 | -27.593 | 41.712 |
| 19 | 219 | 0.251 | -0.288 | -63.041 | 66.290 |
| 20 | 109 | 0.349 | -0.060 | -6.541 | 12.636 |
| 21 | 71 | 0.296 | -0.290 | -20.582 | 20.582 |
| 22 | 44 | 0.341 | -0.196 | -8.606 | 10.454 |
| 23 | 36 | 0.361 | -0.209 | -7.522 | 9.186 |

## Monte Carlo (1000 runs)

| | p50 | p95 |
|---|---|---|
| Max drawdown, shuffled order (R) | 466.0 | 491.9 |
| Max drawdown, bootstrap (R) | 469.5 | 600.2 |

Bootstrap total R: p5 -588.3, p50 -453.3, p95 -311.4. Probability the edge is actually negative: **100%**.

---

_Backtests use mid/bid prices from free feeds, one position per instrument, no overnight financing, no margin limits. They are research, not a forecast and not advice._