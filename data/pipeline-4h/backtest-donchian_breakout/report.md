# donchian_breakout 4h

**Parameters:** lookback=20, adx_min=20, sl_atr=2.0, trail_atr=2.0, rr=None, max_bars=200

**Costs modelled:** spread per instrument (config), slippage 0.2 pips/pts per side, commission 0.0 GBP/round trip, same-bar SL+TP → pessimistic.  
**Sizing:** 1.0% of GBP 10,000 per trade, fixed.

## Headline

| Metric | Value |
|---|---|
| Trades | 1,300 |
| Win rate | 36.4% |
| Expectancy (R) | -0.023 |
| Profit factor | 0.950 |
| Payoff ratio | 1.661 |
| Total R | -29.649 |
| Return % | -29.649 |
| Max drawdown (R) | 112.3 |
| Max drawdown % | 112.3 |
| Sharpe (daily) | -0.272 |
| t-stat of mean R | -0.683 |
| Avg bars held | 13.843 |
| Max consecutive losses | 15 |
| Trades / month | 36.371 |
| First trade | 2024-01-02 |
| Last trade | 2026-12-25 |

![equity](equity.png)

![R distribution](r_distribution.png)

## By instrument

| instrument | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| AUDUSD | 119 | 0.328 | -0.059 | -7.064 | 18.945 |
| EURGBP | 110 | 0.218 | -0.232 | -25.541 | 26.235 |
| EURJPY | 103 | 0.408 | 0.041 | 4.243 | 10.272 |
| EURUSD | 115 | 0.339 | -0.066 | -7.541 | 8.024 |
| GBPJPY | 109 | 0.376 | -0.053 | -5.828 | 19.517 |
| GBPUSD | 112 | 0.429 | 0.116 | 12.952 | 7.712 |
| GER40 | 54 | 0.426 | 0.015 | 0.799 | 13.536 |
| JPN225 | 44 | 0.386 | -0.064 | -2.799 | 12.009 |
| NAS100 | 55 | 0.291 | -0.136 | -7.490 | 11.665 |
| SPX500 | 50 | 0.320 | -0.170 | -8.519 | 14.743 |
| UK100 | 51 | 0.549 | 0.185 | 9.429 | 4.132 |
| US30 | 45 | 0.511 | 0.136 | 6.140 | 6.665 |
| USDCAD | 111 | 0.315 | -0.025 | -2.822 | 17.685 |
| USDCHF | 111 | 0.369 | 0.021 | 2.281 | 18.316 |
| USDJPY | 111 | 0.369 | 0.019 | 2.110 | 17.247 |

## By year

| year | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| 2024 | 414 | 0.394 | 0.129 | 53.423 | 27.457 |
| 2025 | 446 | 0.345 | -0.136 | -60.726 | 65.559 |
| 2026 | 440 | 0.355 | -0.051 | -22.347 | 57.640 |

## By direction

| direction | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| long | 669 | 0.392 | 0.018 | 11.928 | 30.691 |
| short | 631 | 0.334 | -0.066 | -41.578 | 92.084 |

## By exit reason

| exit_reason | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| open_at_end | 9 | 0.667 | 0.430 | 3.869 | 1.041 |
| stop | 258 | 0.000 | -1.024 | -264.2 | 264.2 |
| time | 1 | 1.000 | 3.392 | 3.392 | 0.000 |
| trail_stop | 1,032 | 0.452 | 0.220 | 227.3 | 14.640 |

## By entry hour (UTC)

| entry_hour_utc | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| 0 | 71 | 0.380 | 0.259 | 18.386 | 11.320 |
| 4 | 211 | 0.370 | -0.062 | -13.162 | 21.637 |
| 8 | 200 | 0.385 | 0.089 | 17.844 | 12.461 |
| 12 | 248 | 0.419 | 0.050 | 12.393 | 25.606 |
| 16 | 408 | 0.348 | -0.077 | -31.298 | 44.640 |
| 20 | 162 | 0.278 | -0.209 | -33.812 | 40.719 |

## Monte Carlo (1000 runs)

| | p50 | p95 |
|---|---|---|
| Max drawdown, shuffled order (R) | 60.5 | 86.6 |
| Max drawdown, bootstrap (R) | 62.9 | 120.4 |

Bootstrap total R: p5 -100.8, p50 -31.3, p95 +38.2. Probability the edge is actually negative: **77%**.

---

_Backtests use mid/bid prices from free feeds, one position per instrument, no overnight financing, no margin limits. They are research, not a forecast and not advice._