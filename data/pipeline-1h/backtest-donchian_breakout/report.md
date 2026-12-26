# donchian_breakout 1h

**Parameters:** lookback=20, adx_min=20, sl_atr=2.0, trail_atr=2.0, rr=None, max_bars=200

**Costs modelled:** spread per instrument (config), slippage 0.2 pips/pts per side, commission 0.0 GBP/round trip, same-bar SL+TP → pessimistic.  
**Sizing:** 1.0% of GBP 10,000 per trade, fixed.

## Headline

| Metric | Value |
|---|---|
| Trades | 4,887 |
| Win rate | 32.6% |
| Expectancy (R) | -0.095 |
| Profit factor | 0.815 |
| Payoff ratio | 1.689 |
| Total R | -462.5 |
| Return % | -462.5 |
| Max drawdown (R) | 498.0 |
| Max drawdown % | 498.0 |
| Sharpe (daily) | -2.210 |
| t-stat of mean R | -5.312 |
| Avg bars held | 13.735 |
| Max consecutive losses | 31 |
| Trades / month | 136.9 |
| First trade | 2024-01-02 |
| Last trade | 2026-12-25 |

> Return below -100%: with fixed-size risk this strategy would have emptied the account. Read the R figures; the % is just arithmetic.

![equity](equity.png)

![R distribution](r_distribution.png)

## By instrument

| instrument | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| AUDUSD | 455 | 0.299 | -0.136 | -61.653 | 82.545 |
| EURGBP | 405 | 0.279 | -0.310 | -125.4 | 125.4 |
| EURJPY | 419 | 0.337 | -0.111 | -46.677 | 48.809 |
| EURUSD | 468 | 0.335 | -0.101 | -47.315 | 54.076 |
| GBPJPY | 427 | 0.335 | -0.104 | -44.309 | 47.844 |
| GBPUSD | 486 | 0.327 | -0.076 | -36.774 | 46.522 |
| GER40 | 183 | 0.361 | 0.052 | 9.573 | 23.217 |
| JPN225 | 165 | 0.352 | 0.147 | 24.213 | 11.461 |
| NAS100 | 159 | 0.340 | 0.016 | 2.579 | 15.009 |
| SPX500 | 160 | 0.350 | -0.170 | -27.233 | 33.834 |
| UK100 | 185 | 0.330 | 0.096 | 17.710 | 19.944 |
| US30 | 155 | 0.348 | -0.002 | -0.266 | 26.790 |
| USDCAD | 342 | 0.333 | -0.102 | -34.773 | 38.895 |
| USDCHF | 429 | 0.308 | -0.163 | -69.870 | 72.741 |
| USDJPY | 449 | 0.327 | -0.050 | -22.312 | 28.902 |

## By year

| year | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| 2024 | 1,556 | 0.319 | -0.087 | -135.0 | 138.3 |
| 2025 | 1,697 | 0.329 | -0.121 | -205.5 | 216.9 |
| 2026 | 1,634 | 0.328 | -0.075 | -122.0 | 188.1 |

## By direction

| direction | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| long | 2,493 | 0.336 | -0.067 | -167.3 | 192.8 |
| short | 2,394 | 0.315 | -0.123 | -295.3 | 322.4 |

## By exit reason

| exit_reason | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| open_at_end | 5 | 0.800 | 3.100 | 15.501 | 0.067 |
| stop | 1,203 | 0.000 | -1.044 | -1,256.3 | 1,256.3 |
| time | 5 | 1.000 | 3.124 | 15.622 | 0.000 |
| trail_stop | 3,674 | 0.431 | 0.208 | 762.7 | 23.332 |

## By entry hour (UTC)

| entry_hour_utc | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| 0 | 110 | 0.336 | -0.120 | -13.215 | 17.426 |
| 1 | 267 | 0.393 | 0.060 | 16.035 | 16.457 |
| 2 | 133 | 0.353 | 0.063 | 8.328 | 14.856 |
| 3 | 100 | 0.250 | -0.112 | -11.248 | 19.232 |
| 4 | 107 | 0.336 | -0.067 | -7.132 | 21.864 |
| 5 | 106 | 0.208 | -0.461 | -48.861 | 51.537 |
| 6 | 117 | 0.368 | 0.057 | 6.619 | 12.930 |
| 7 | 162 | 0.333 | -0.097 | -15.649 | 25.355 |
| 8 | 330 | 0.345 | -0.023 | -7.526 | 35.952 |
| 9 | 280 | 0.336 | -0.067 | -18.653 | 42.144 |
| 10 | 219 | 0.292 | -0.207 | -45.231 | 45.421 |
| 11 | 189 | 0.323 | -0.157 | -29.645 | 39.948 |
| 12 | 213 | 0.254 | -0.241 | -51.249 | 64.261 |
| 13 | 412 | 0.299 | -0.158 | -65.091 | 70.462 |
| 14 | 521 | 0.330 | -0.041 | -21.239 | 49.609 |
| 15 | 494 | 0.370 | -0.042 | -20.964 | 52.791 |
| 16 | 280 | 0.350 | -0.045 | -12.584 | 27.199 |
| 17 | 200 | 0.355 | 0.052 | 10.400 | 24.601 |
| 18 | 166 | 0.271 | -0.169 | -28.001 | 42.120 |
| 19 | 220 | 0.255 | -0.286 | -62.950 | 66.198 |
| 20 | 109 | 0.349 | -0.047 | -5.105 | 12.636 |
| 21 | 71 | 0.296 | -0.312 | -22.154 | 22.154 |
| 22 | 44 | 0.341 | -0.204 | -8.954 | 10.454 |
| 23 | 37 | 0.351 | -0.228 | -8.449 | 10.113 |

## Monte Carlo (1000 runs)

| | p50 | p95 |
|---|---|---|
| Max drawdown, shuffled order (R) | 475.0 | 498.8 |
| Max drawdown, bootstrap (R) | 476.3 | 620.0 |

Bootstrap total R: p5 -607.1, p50 -460.1, p95 -323.7. Probability the edge is actually negative: **100%**.

---

_Backtests use mid/bid prices from free feeds, one position per instrument, no overnight financing, no margin limits. They are research, not a forecast and not advice._