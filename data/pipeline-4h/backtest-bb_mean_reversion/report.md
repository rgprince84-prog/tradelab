# bb_mean_reversion 4h

**Parameters:** period=20, std=2.0, adx_max=20, sl_atr_buffer=0.5, max_bars=30

**Costs modelled:** spread per instrument (config), slippage 0.2 pips/pts per side, commission 0.0 GBP/round trip, same-bar SL+TP → pessimistic.  
**Sizing:** 1.0% of GBP 10,000 per trade, fixed.

## Headline

| Metric | Value |
|---|---|
| Trades | 847 |
| Win rate | 51.2% |
| Expectancy (R) | -0.020 |
| Profit factor | 0.961 |
| Payoff ratio | 0.915 |
| Total R | -16.723 |
| Return % | -16.723 |
| Max drawdown (R) | 58.941 |
| Max drawdown % | 58.941 |
| Sharpe (daily) | -0.146 |
| t-stat of mean R | -0.504 |
| Avg bars held | 4.050 |
| Max consecutive losses | 11 |
| Trades / month | 24.209 |
| First trade | 2024-01-04 |
| Last trade | 2026-12-04 |

![equity](equity.png)

![R distribution](r_distribution.png)

## By instrument

| instrument | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| AUDUSD | 67 | 0.537 | 0.071 | 4.739 | 7.613 |
| EURGBP | 74 | 0.473 | -0.169 | -12.490 | 17.115 |
| EURJPY | 82 | 0.402 | -0.309 | -25.301 | 29.860 |
| EURUSD | 61 | 0.475 | -0.050 | -3.033 | 12.397 |
| GBPJPY | 93 | 0.581 | 0.100 | 9.343 | 7.045 |
| GBPUSD | 74 | 0.514 | 0.078 | 5.788 | 8.658 |
| GER40 | 43 | 0.535 | 0.038 | 1.644 | 7.105 |
| JPN225 | 27 | 0.444 | -0.292 | -7.872 | 9.688 |
| NAS100 | 18 | 0.556 | -0.004 | -0.079 | 5.109 |
| SPX500 | 26 | 0.577 | 0.256 | 6.664 | 7.520 |
| UK100 | 49 | 0.531 | 0.054 | 2.648 | 6.781 |
| US30 | 33 | 0.545 | 0.072 | 2.376 | 7.058 |
| USDCAD | 56 | 0.571 | 0.006 | 0.354 | 6.086 |
| USDCHF | 76 | 0.566 | 0.125 | 9.477 | 6.788 |
| USDJPY | 68 | 0.441 | -0.161 | -10.981 | 14.412 |

## By year

| year | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| 2024 | 268 | 0.515 | 0.018 | 4.916 | 20.206 |
| 2025 | 307 | 0.479 | -0.118 | -36.111 | 46.416 |
| 2026 | 272 | 0.548 | 0.053 | 14.472 | 13.261 |

## By direction

| direction | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| long | 367 | 0.583 | 0.047 | 17.207 | 19.223 |
| short | 480 | 0.458 | -0.071 | -33.930 | 53.140 |

## By exit reason

| exit_reason | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| open_at_end | 1 | 0.000 | -0.212 | -0.212 | 0.212 |
| stop | 407 | 0.000 | -1.052 | -428.0 | 428.0 |
| target | 432 | 0.995 | 0.948 | 409.5 | 0.027 |
| time | 7 | 0.571 | 0.277 | 1.940 | 0.717 |

## By entry hour (UTC)

| entry_hour_utc | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| 0 | 149 | 0.403 | -0.084 | -12.458 | 28.308 |
| 4 | 137 | 0.511 | -0.038 | -5.211 | 17.538 |
| 8 | 113 | 0.611 | 0.205 | 23.154 | 7.141 |
| 12 | 140 | 0.471 | -0.126 | -17.598 | 30.435 |
| 16 | 154 | 0.545 | -0.086 | -13.185 | 22.818 |
| 20 | 154 | 0.552 | 0.056 | 8.575 | 17.010 |

## Monte Carlo (1000 runs)

| | p50 | p95 |
|---|---|---|
| Max drawdown, shuffled order (R) | 43.3 | 61.9 |
| Max drawdown, bootstrap (R) | 44.9 | 86.1 |

Bootstrap total R: p5 -71.1, p50 -17.6, p95 +35.2. Probability the edge is actually negative: **70%**.

---

_Backtests use mid/bid prices from free feeds, one position per instrument, no overnight financing, no margin limits. They are research, not a forecast and not advice._