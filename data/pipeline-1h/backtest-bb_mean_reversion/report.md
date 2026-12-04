# bb_mean_reversion 1h

**Parameters:** period=20, std=2.0, adx_max=20, sl_atr_buffer=0.5, max_bars=30

**Costs modelled:** spread per instrument (config), slippage 0.2 pips/pts per side, commission 0.0 GBP/round trip, same-bar SL+TP → pessimistic.  
**Sizing:** 1.0% of GBP 10,000 per trade, fixed.

## Headline

| Metric | Value |
|---|---|
| Trades | 3,037 |
| Win rate | 53.6% |
| Expectancy (R) | -0.085 |
| Profit factor | 0.828 |
| Payoff ratio | 0.717 |
| Total R | -258.1 |
| Return % | -258.1 |
| Max drawdown (R) | 261.9 |
| Max drawdown % | 261.9 |
| Sharpe (daily) | -2.230 |
| t-stat of mean R | -4.301 |
| Avg bars held | 4.254 |
| Max consecutive losses | 15 |
| Trades / month | 86.886 |
| First trade | 2024-01-05 |
| Last trade | 2026-12-04 |

> Return below -100%: with fixed-size risk this strategy would have emptied the account. Read the R figures; the % is just arithmetic.

![equity](equity.png)

![R distribution](r_distribution.png)

## By instrument

| instrument | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| AUDUSD | 305 | 0.505 | -0.143 | -43.664 | 48.911 |
| EURGBP | 295 | 0.617 | 0.006 | 1.629 | 13.749 |
| EURJPY | 284 | 0.549 | -0.025 | -7.091 | 25.934 |
| EURUSD | 288 | 0.483 | -0.151 | -43.486 | 47.130 |
| GBPJPY | 315 | 0.568 | -0.046 | -14.568 | 30.566 |
| GBPUSD | 281 | 0.523 | -0.045 | -12.606 | 35.851 |
| GER40 | 91 | 0.385 | -0.310 | -28.213 | 31.943 |
| JPN225 | 37 | 0.351 | -0.313 | -11.579 | 13.061 |
| NAS100 | 51 | 0.451 | -0.334 | -17.055 | 20.180 |
| SPX500 | 48 | 0.458 | -0.295 | -14.147 | 16.928 |
| UK100 | 82 | 0.512 | -0.004 | -0.316 | 13.986 |
| US30 | 74 | 0.419 | -0.165 | -12.210 | 18.922 |
| USDCAD | 281 | 0.605 | -0.053 | -14.863 | 22.678 |
| USDCHF | 329 | 0.584 | -0.062 | -20.304 | 28.316 |
| USDJPY | 276 | 0.518 | -0.071 | -19.607 | 25.747 |

## By year

| year | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| 2024 | 1,027 | 0.547 | -0.095 | -97.075 | 101.7 |
| 2025 | 1,065 | 0.529 | -0.087 | -92.349 | 114.5 |
| 2026 | 945 | 0.532 | -0.073 | -68.655 | 83.088 |

## By direction

| direction | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| long | 1,353 | 0.550 | -0.076 | -102.2 | 110.3 |
| short | 1,684 | 0.525 | -0.093 | -155.9 | 182.4 |

## By exit reason

| exit_reason | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| open_at_end | 1 | 1.000 | 0.973 | 0.973 | 0.000 |
| stop | 1,374 | 0.000 | -1.090 | -1,497.7 | 1,497.7 |
| target | 1,647 | 0.982 | 0.750 | 1,235.5 | 0.068 |
| time | 15 | 0.667 | 0.212 | 3.180 | 0.688 |

## By entry hour (UTC)

| entry_hour_utc | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| 0 | 26 | 0.654 | -0.006 | -0.160 | 3.145 |
| 1 | 33 | 0.606 | -0.010 | -0.325 | 4.522 |
| 2 | 75 | 0.560 | -0.044 | -3.333 | 13.645 |
| 3 | 110 | 0.491 | -0.128 | -14.065 | 21.379 |
| 4 | 86 | 0.453 | -0.176 | -15.127 | 18.214 |
| 5 | 59 | 0.356 | -0.292 | -17.243 | 23.798 |
| 6 | 73 | 0.479 | -0.027 | -1.950 | 14.407 |
| 7 | 93 | 0.516 | -0.179 | -16.673 | 20.636 |
| 8 | 110 | 0.591 | -0.095 | -10.444 | 20.658 |
| 9 | 174 | 0.615 | -0.047 | -8.193 | 14.067 |
| 10 | 209 | 0.545 | -0.102 | -21.249 | 29.818 |
| 11 | 218 | 0.528 | -0.126 | -27.563 | 38.539 |
| 12 | 193 | 0.523 | -0.032 | -6.235 | 24.035 |
| 13 | 162 | 0.537 | -0.139 | -22.581 | 25.988 |
| 14 | 204 | 0.578 | -0.117 | -23.826 | 32.379 |
| 15 | 231 | 0.580 | -0.053 | -12.354 | 16.433 |
| 16 | 230 | 0.548 | -0.132 | -30.412 | 38.904 |
| 17 | 236 | 0.534 | -0.058 | -13.571 | 25.631 |
| 18 | 161 | 0.497 | -0.172 | -27.742 | 41.162 |
| 19 | 119 | 0.496 | -0.058 | -6.913 | 12.757 |
| 20 | 81 | 0.605 | 0.179 | 14.474 | 6.528 |
| 21 | 80 | 0.450 | 0.031 | 2.505 | 11.615 |
| 22 | 48 | 0.417 | 0.084 | 4.011 | 9.836 |
| 23 | 26 | 0.577 | 0.034 | 0.889 | 4.979 |

## Monte Carlo (1000 runs)

| | p50 | p95 |
|---|---|---|
| Max drawdown, shuffled order (R) | 267.6 | 288.7 |
| Max drawdown, bootstrap (R) | 271.7 | 359.5 |

Bootstrap total R: p5 -351.5, p50 -260.4, p95 -156.2. Probability the edge is actually negative: **100%**.

---

_Backtests use mid/bid prices from free feeds, one position per instrument, no overnight financing, no margin limits. They are research, not a forecast and not advice._