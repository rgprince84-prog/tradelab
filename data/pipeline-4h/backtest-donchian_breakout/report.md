# donchian_breakout 4h

**Parameters:** lookback=20, adx_min=20, sl_atr=2.0, trail_atr=2.0, rr=None, max_bars=200

**Costs modelled:** spread per instrument (config), slippage 0.2 pips/pts per side, commission 0.0 GBP/round trip, same-bar SL+TP → pessimistic.  
**Sizing:** 1.0% of GBP 10,000 per trade, fixed.

## Headline

| Metric | Value |
|---|---|
| Trades | 1,290 |
| Win rate | 36.3% |
| Expectancy (R) | -0.025 |
| Profit factor | 0.945 |
| Payoff ratio | 1.660 |
| Total R | -32.359 |
| Return % | -32.359 |
| Max drawdown (R) | 114.3 |
| Max drawdown % | 114.3 |
| Sharpe (daily) | -0.302 |
| t-stat of mean R | -0.747 |
| Avg bars held | 13.864 |
| Max consecutive losses | 15 |
| Trades / month | 36.359 |
| First trade | 2024-01-02 |
| Last trade | 2026-12-18 |

![equity](equity.png)

![R distribution](r_distribution.png)

## By instrument

| instrument | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| AUDUSD | 118 | 0.322 | -0.070 | -8.205 | 18.941 |
| EURGBP | 110 | 0.218 | -0.232 | -25.545 | 26.240 |
| EURJPY | 102 | 0.412 | 0.049 | 5.005 | 10.272 |
| EURUSD | 115 | 0.339 | -0.066 | -7.541 | 8.024 |
| GBPJPY | 108 | 0.380 | -0.045 | -4.812 | 19.514 |
| GBPUSD | 111 | 0.432 | 0.126 | 13.969 | 7.709 |
| GER40 | 53 | 0.415 | -0.014 | -0.745 | 13.536 |
| JPN225 | 44 | 0.386 | -0.064 | -2.799 | 12.009 |
| NAS100 | 54 | 0.296 | -0.155 | -8.352 | 11.665 |
| SPX500 | 50 | 0.320 | -0.190 | -9.505 | 14.743 |
| UK100 | 50 | 0.540 | 0.181 | 9.036 | 4.132 |
| US30 | 44 | 0.500 | 0.119 | 5.258 | 6.665 |
| USDCAD | 110 | 0.309 | -0.027 | -2.923 | 17.685 |
| USDCHF | 111 | 0.369 | 0.021 | 2.306 | 18.291 |
| USDJPY | 110 | 0.373 | 0.023 | 2.495 | 16.863 |

## By year

| year | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| 2024 | 414 | 0.394 | 0.129 | 53.423 | 27.457 |
| 2025 | 446 | 0.345 | -0.136 | -60.726 | 65.559 |
| 2026 | 430 | 0.351 | -0.058 | -25.056 | 58.531 |

## By direction

| direction | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| long | 661 | 0.390 | 0.014 | 9.215 | 30.691 |
| short | 629 | 0.334 | -0.066 | -41.574 | 94.141 |

## By exit reason

| exit_reason | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| open_at_end | 1 | 1.000 | 0.025 | 0.025 | 0.000 |
| stop | 256 | 0.000 | -1.024 | -262.2 | 262.2 |
| time | 1 | 1.000 | 3.392 | 3.392 | 0.000 |
| trail_stop | 1,032 | 0.452 | 0.219 | 226.4 | 14.640 |

## By entry hour (UTC)

| entry_hour_utc | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| 0 | 71 | 0.380 | 0.259 | 18.386 | 11.320 |
| 4 | 211 | 0.370 | -0.062 | -13.157 | 21.632 |
| 8 | 200 | 0.385 | 0.089 | 17.843 | 12.461 |
| 12 | 245 | 0.416 | 0.046 | 11.242 | 25.606 |
| 16 | 402 | 0.348 | -0.080 | -32.006 | 45.566 |
| 20 | 161 | 0.273 | -0.215 | -34.667 | 40.691 |

## Monte Carlo (1000 runs)

| | p50 | p95 |
|---|---|---|
| Max drawdown, shuffled order (R) | 61.5 | 88.6 |
| Max drawdown, bootstrap (R) | 65.5 | 124.8 |

Bootstrap total R: p5 -106.1, p50 -33.1, p95 +41.6. Probability the edge is actually negative: **77%**.

---

_Backtests use mid/bid prices from free feeds, one position per instrument, no overnight financing, no margin limits. They are research, not a forecast and not advice._