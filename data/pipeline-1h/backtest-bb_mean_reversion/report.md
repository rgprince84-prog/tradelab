# bb_mean_reversion 1h

**Parameters:** period=20, std=2.0, adx_max=20, sl_atr_buffer=0.5, max_bars=30

**Costs modelled:** spread per instrument (config), slippage 0.2 pips/pts per side, commission 0.0 GBP/round trip, same-bar SL+TP → pessimistic.  
**Sizing:** 1.0% of GBP 10,000 per trade, fixed.

## Headline

| Metric | Value |
|---|---|
| Trades | 3,075 |
| Win rate | 53.5% |
| Expectancy (R) | -0.086 |
| Profit factor | 0.827 |
| Payoff ratio | 0.719 |
| Total R | -264.1 |
| Return % | -264.1 |
| Max drawdown (R) | 264.5 |
| Max drawdown % | 264.5 |
| Sharpe (daily) | -2.255 |
| t-stat of mean R | -4.370 |
| Avg bars held | 4.245 |
| Max consecutive losses | 15 |
| Trades / month | 86.830 |
| First trade | 2024-01-05 |
| Last trade | 2026-12-18 |

> Return below -100%: with fixed-size risk this strategy would have emptied the account. Read the R figures; the % is just arithmetic.

![equity](equity.png)

![R distribution](r_distribution.png)

## By instrument

| instrument | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| AUDUSD | 309 | 0.508 | -0.135 | -41.785 | 48.905 |
| EURGBP | 303 | 0.611 | -0.003 | -0.889 | 13.790 |
| EURJPY | 289 | 0.550 | -0.027 | -7.872 | 25.934 |
| EURUSD | 289 | 0.484 | -0.147 | -42.435 | 47.115 |
| GBPJPY | 318 | 0.563 | -0.056 | -17.736 | 30.566 |
| GBPUSD | 283 | 0.523 | -0.038 | -10.613 | 35.851 |
| GER40 | 93 | 0.387 | -0.312 | -29.038 | 32.768 |
| JPN225 | 38 | 0.342 | -0.364 | -13.826 | 15.307 |
| NAS100 | 51 | 0.451 | -0.334 | -17.056 | 20.180 |
| SPX500 | 48 | 0.458 | -0.295 | -14.147 | 16.928 |
| UK100 | 82 | 0.512 | -0.003 | -0.269 | 13.986 |
| US30 | 76 | 0.421 | -0.143 | -10.843 | 18.922 |
| USDCAD | 284 | 0.606 | -0.049 | -13.943 | 23.104 |
| USDCHF | 336 | 0.577 | -0.074 | -24.847 | 28.573 |
| USDJPY | 276 | 0.518 | -0.068 | -18.775 | 25.749 |

## By year

| year | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| 2024 | 1,027 | 0.547 | -0.095 | -97.075 | 101.7 |
| 2025 | 1,065 | 0.529 | -0.087 | -92.349 | 114.5 |
| 2026 | 983 | 0.529 | -0.076 | -74.649 | 85.654 |

## By direction

| direction | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| long | 1,368 | 0.548 | -0.074 | -101.6 | 110.0 |
| short | 1,707 | 0.524 | -0.095 | -162.5 | 182.4 |

## By exit reason

| exit_reason | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| open_at_end | 1 | 0.000 | -0.437 | -0.437 | 0.437 |
| stop | 1,394 | 0.000 | -1.090 | -1,520.1 | 1,520.1 |
| target | 1,665 | 0.982 | 0.753 | 1,253.3 | 0.068 |
| time | 15 | 0.667 | 0.212 | 3.180 | 0.688 |

## By entry hour (UTC)

| entry_hour_utc | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| 0 | 27 | 0.630 | -0.045 | -1.204 | 3.145 |
| 1 | 33 | 0.606 | -0.010 | -0.325 | 4.522 |
| 2 | 75 | 0.560 | -0.044 | -3.318 | 13.645 |
| 3 | 112 | 0.491 | -0.122 | -13.718 | 22.436 |
| 4 | 87 | 0.460 | -0.164 | -14.227 | 18.216 |
| 5 | 60 | 0.350 | -0.324 | -19.469 | 23.777 |
| 6 | 74 | 0.473 | -0.040 | -2.989 | 14.365 |
| 7 | 94 | 0.521 | -0.172 | -16.197 | 20.631 |
| 8 | 111 | 0.595 | -0.092 | -10.258 | 20.658 |
| 9 | 176 | 0.619 | -0.040 | -7.104 | 13.723 |
| 10 | 212 | 0.542 | -0.105 | -22.246 | 29.824 |
| 11 | 221 | 0.525 | -0.131 | -29.054 | 39.195 |
| 12 | 196 | 0.520 | -0.040 | -7.919 | 24.035 |
| 13 | 165 | 0.533 | -0.146 | -24.095 | 25.989 |
| 14 | 206 | 0.573 | -0.126 | -25.916 | 32.426 |
| 15 | 234 | 0.581 | -0.053 | -12.378 | 17.292 |
| 16 | 233 | 0.541 | -0.138 | -32.154 | 38.906 |
| 17 | 238 | 0.538 | -0.050 | -11.955 | 25.631 |
| 18 | 161 | 0.497 | -0.159 | -25.645 | 41.162 |
| 19 | 120 | 0.492 | -0.066 | -7.875 | 12.757 |
| 20 | 84 | 0.607 | 0.184 | 15.460 | 6.528 |
| 21 | 81 | 0.457 | 0.040 | 3.211 | 11.617 |
| 22 | 49 | 0.408 | 0.090 | 4.416 | 9.836 |
| 23 | 26 | 0.577 | 0.034 | 0.889 | 4.979 |

## Monte Carlo (1000 runs)

| | p50 | p95 |
|---|---|---|
| Max drawdown, shuffled order (R) | 273.5 | 292.1 |
| Max drawdown, bootstrap (R) | 274.1 | 370.6 |

Bootstrap total R: p5 -361.2, p50 -261.7, p95 -160.1. Probability the edge is actually negative: **100%**.

---

_Backtests use mid/bid prices from free feeds, one position per instrument, no overnight financing, no margin limits. They are research, not a forecast and not advice._