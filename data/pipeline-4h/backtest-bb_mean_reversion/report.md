# bb_mean_reversion 4h

**Parameters:** period=20, std=2.0, adx_max=20, sl_atr_buffer=0.5, max_bars=30

**Costs modelled:** spread per instrument (config), slippage 0.2 pips/pts per side, commission 0.0 GBP/round trip, same-bar SL+TP → pessimistic.  
**Sizing:** 1.0% of GBP 10,000 per trade, fixed.

## Headline

| Metric | Value |
|---|---|
| Trades | 858 |
| Win rate | 51.2% |
| Expectancy (R) | -0.018 |
| Profit factor | 0.965 |
| Payoff ratio | 0.921 |
| Total R | -15.221 |
| Return % | -15.221 |
| Max drawdown (R) | 59.174 |
| Max drawdown % | 59.174 |
| Sharpe (daily) | -0.120 |
| t-stat of mean R | -0.454 |
| Avg bars held | 4.066 |
| Max consecutive losses | 11 |
| Trades / month | 24.363 |
| First trade | 2024-01-04 |
| Last trade | 2026-12-11 |

![equity](equity.png)

![R distribution](r_distribution.png)

## By instrument

| instrument | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| AUDUSD | 67 | 0.537 | 0.059 | 3.937 | 7.613 |
| EURGBP | 75 | 0.480 | -0.144 | -10.785 | 17.116 |
| EURJPY | 84 | 0.405 | -0.289 | -24.248 | 29.860 |
| EURUSD | 61 | 0.475 | -0.050 | -3.029 | 12.397 |
| GBPJPY | 94 | 0.585 | 0.121 | 11.363 | 7.045 |
| GBPUSD | 75 | 0.520 | 0.102 | 7.624 | 8.658 |
| GER40 | 43 | 0.535 | 0.038 | 1.644 | 7.105 |
| JPN225 | 27 | 0.444 | -0.292 | -7.872 | 9.688 |
| NAS100 | 18 | 0.556 | -0.004 | -0.079 | 5.109 |
| SPX500 | 27 | 0.556 | 0.209 | 5.656 | 7.520 |
| UK100 | 49 | 0.531 | 0.054 | 2.648 | 6.781 |
| US30 | 34 | 0.529 | 0.051 | 1.724 | 7.058 |
| USDCAD | 58 | 0.569 | -0.004 | -0.246 | 6.088 |
| USDCHF | 77 | 0.558 | 0.110 | 8.448 | 7.817 |
| USDJPY | 69 | 0.435 | -0.174 | -12.005 | 14.412 |

## By year

| year | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| 2024 | 268 | 0.515 | 0.018 | 4.916 | 20.439 |
| 2025 | 307 | 0.479 | -0.118 | -36.111 | 46.416 |
| 2026 | 283 | 0.544 | 0.056 | 15.974 | 14.380 |

## By direction

| direction | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| long | 370 | 0.581 | 0.041 | 15.163 | 19.223 |
| short | 488 | 0.459 | -0.062 | -30.384 | 53.144 |

## By exit reason

| exit_reason | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| open_at_end | 1 | 0.000 | -0.653 | -0.653 | 0.653 |
| stop | 413 | 0.000 | -1.051 | -434.1 | 434.1 |
| target | 437 | 0.995 | 0.956 | 417.6 | 0.027 |
| time | 7 | 0.571 | 0.277 | 1.940 | 0.717 |

## By entry hour (UTC)

| entry_hour_utc | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| 0 | 154 | 0.409 | -0.069 | -10.552 | 28.308 |
| 4 | 137 | 0.511 | -0.038 | -5.205 | 17.538 |
| 8 | 113 | 0.611 | 0.205 | 23.154 | 7.141 |
| 12 | 140 | 0.471 | -0.126 | -17.598 | 30.436 |
| 16 | 158 | 0.532 | -0.112 | -17.699 | 23.868 |
| 20 | 156 | 0.558 | 0.081 | 12.679 | 17.010 |

## Monte Carlo (1000 runs)

| | p50 | p95 |
|---|---|---|
| Max drawdown, shuffled order (R) | 42.9 | 61.6 |
| Max drawdown, bootstrap (R) | 44.4 | 84.5 |

Bootstrap total R: p5 -70.6, p50 -14.6, p95 +39.0. Probability the edge is actually negative: **67%**.

---

_Backtests use mid/bid prices from free feeds, one position per instrument, no overnight financing, no margin limits. They are research, not a forecast and not advice._