# donchian_breakout 1h

**Parameters:** lookback=20, adx_min=20, sl_atr=2.0, trail_atr=2.0, rr=None, max_bars=200

**Costs modelled:** spread per instrument (config), slippage 0.2 pips/pts per side, commission 0.0 GBP/round trip, same-bar SL+TP → pessimistic.  
**Sizing:** 1.0% of GBP 10,000 per trade, fixed.

## Headline

| Metric | Value |
|---|---|
| Trades | 4,823 |
| Win rate | 32.6% |
| Expectancy (R) | -0.096 |
| Profit factor | 0.813 |
| Payoff ratio | 1.682 |
| Total R | -461.1 |
| Return % | -461.1 |
| Max drawdown (R) | 495.1 |
| Max drawdown % | 495.1 |
| Sharpe (daily) | -2.231 |
| t-stat of mean R | -5.344 |
| Avg bars held | 13.731 |
| Max consecutive losses | 28 |
| Trades / month | 136.7 |
| First trade | 2024-01-02 |
| Last trade | 2026-12-11 |

> Return below -100%: with fixed-size risk this strategy would have emptied the account. Read the R figures; the % is just arithmetic.

![equity](equity.png)

![R distribution](r_distribution.png)

## By instrument

| instrument | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| AUDUSD | 445 | 0.299 | -0.139 | -61.768 | 81.695 |
| EURGBP | 401 | 0.279 | -0.306 | -122.6 | 122.6 |
| EURJPY | 412 | 0.337 | -0.107 | -44.048 | 47.867 |
| EURUSD | 460 | 0.337 | -0.098 | -45.158 | 53.139 |
| GBPJPY | 423 | 0.333 | -0.101 | -42.757 | 47.840 |
| GBPUSD | 483 | 0.325 | -0.083 | -40.183 | 47.431 |
| GER40 | 181 | 0.359 | 0.029 | 5.282 | 23.215 |
| JPN225 | 163 | 0.350 | 0.145 | 23.619 | 10.454 |
| NAS100 | 158 | 0.335 | 0.012 | 1.841 | 15.489 |
| SPX500 | 158 | 0.348 | -0.185 | -29.171 | 31.637 |
| UK100 | 183 | 0.322 | 0.065 | 11.941 | 19.944 |
| US30 | 154 | 0.344 | -0.035 | -5.370 | 26.789 |
| USDCAD | 337 | 0.338 | -0.091 | -30.664 | 36.799 |
| USDCHF | 422 | 0.313 | -0.156 | -65.927 | 72.504 |
| USDJPY | 443 | 0.332 | -0.036 | -16.155 | 23.574 |

## By year

| year | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| 2024 | 1,556 | 0.319 | -0.087 | -135.0 | 140.4 |
| 2025 | 1,697 | 0.329 | -0.121 | -205.5 | 216.4 |
| 2026 | 1,570 | 0.329 | -0.077 | -120.6 | 183.2 |

## By direction

| direction | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| long | 2,462 | 0.337 | -0.068 | -167.2 | 185.2 |
| short | 2,361 | 0.315 | -0.124 | -293.9 | 321.2 |

## By exit reason

| exit_reason | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| open_at_end | 2 | 1.000 | 0.564 | 1.129 | 0.000 |
| stop | 1,186 | 0.000 | -1.045 | -1,238.8 | 1,238.8 |
| time | 5 | 1.000 | 3.124 | 15.622 | 0.000 |
| trail_stop | 3,630 | 0.431 | 0.210 | 760.9 | 23.413 |

## By entry hour (UTC)

| entry_hour_utc | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| 0 | 109 | 0.339 | -0.112 | -12.208 | 17.426 |
| 1 | 267 | 0.393 | 0.060 | 16.040 | 16.454 |
| 2 | 133 | 0.353 | 0.063 | 8.341 | 14.843 |
| 3 | 100 | 0.250 | -0.112 | -11.241 | 19.232 |
| 4 | 107 | 0.336 | -0.067 | -7.140 | 21.863 |
| 5 | 105 | 0.210 | -0.455 | -47.799 | 50.477 |
| 6 | 114 | 0.360 | 0.036 | 4.122 | 12.930 |
| 7 | 160 | 0.338 | -0.088 | -14.070 | 25.355 |
| 8 | 325 | 0.335 | -0.040 | -13.081 | 35.746 |
| 9 | 275 | 0.335 | -0.076 | -20.979 | 42.693 |
| 10 | 218 | 0.294 | -0.205 | -44.736 | 44.926 |
| 11 | 187 | 0.321 | -0.155 | -29.060 | 39.948 |
| 12 | 212 | 0.255 | -0.238 | -50.524 | 64.261 |
| 13 | 406 | 0.303 | -0.147 | -59.860 | 70.462 |
| 14 | 512 | 0.330 | -0.039 | -19.985 | 48.653 |
| 15 | 486 | 0.372 | -0.054 | -26.109 | 49.853 |
| 16 | 275 | 0.353 | -0.041 | -11.242 | 27.091 |
| 17 | 197 | 0.360 | 0.062 | 12.116 | 24.601 |
| 18 | 165 | 0.279 | -0.155 | -25.558 | 40.977 |
| 19 | 218 | 0.248 | -0.292 | -63.707 | 66.290 |
| 20 | 104 | 0.346 | -0.085 | -8.857 | 12.636 |
| 21 | 69 | 0.304 | -0.292 | -20.130 | 20.130 |
| 22 | 43 | 0.349 | -0.184 | -7.932 | 10.454 |
| 23 | 36 | 0.361 | -0.209 | -7.522 | 9.186 |

## Monte Carlo (1000 runs)

| | p50 | p95 |
|---|---|---|
| Max drawdown, shuffled order (R) | 474.1 | 498.6 |
| Max drawdown, bootstrap (R) | 476.5 | 616.6 |

Bootstrap total R: p5 -603.7, p50 -459.4, p95 -314.5. Probability the edge is actually negative: **100%**.

---

_Backtests use mid/bid prices from free feeds, one position per instrument, no overnight financing, no margin limits. They are research, not a forecast and not advice._