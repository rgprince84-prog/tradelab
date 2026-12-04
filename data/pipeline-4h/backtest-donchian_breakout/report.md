# donchian_breakout 4h

**Parameters:** lookback=20, adx_min=20, sl_atr=2.0, trail_atr=2.0, rr=None, max_bars=200

**Costs modelled:** spread per instrument (config), slippage 0.2 pips/pts per side, commission 0.0 GBP/round trip, same-bar SL+TP → pessimistic.  
**Sizing:** 1.0% of GBP 10,000 per trade, fixed.

## Headline

| Metric | Value |
|---|---|
| Trades | 1,276 |
| Win rate | 36.0% |
| Expectancy (R) | -0.027 |
| Profit factor | 0.942 |
| Payoff ratio | 1.676 |
| Total R | -34.238 |
| Return % | -34.238 |
| Max drawdown (R) | 113.3 |
| Max drawdown % | 113.3 |
| Sharpe (daily) | -0.324 |
| t-stat of mean R | -0.793 |
| Avg bars held | 13.850 |
| Max consecutive losses | 15 |
| Trades / month | 36.437 |
| First trade | 2024-01-02 |
| Last trade | 2026-12-04 |

![equity](equity.png)

![R distribution](r_distribution.png)

## By instrument

| instrument | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| AUDUSD | 117 | 0.316 | -0.086 | -10.081 | 18.945 |
| EURGBP | 109 | 0.220 | -0.225 | -24.510 | 26.235 |
| EURJPY | 102 | 0.412 | 0.049 | 5.006 | 10.272 |
| EURUSD | 114 | 0.333 | -0.069 | -7.914 | 8.024 |
| GBPJPY | 107 | 0.374 | -0.046 | -4.956 | 19.517 |
| GBPUSD | 110 | 0.427 | 0.113 | 12.404 | 7.712 |
| GER40 | 52 | 0.404 | -0.008 | -0.406 | 13.536 |
| JPN225 | 44 | 0.386 | -0.064 | -2.799 | 12.009 |
| NAS100 | 54 | 0.296 | -0.137 | -7.421 | 11.665 |
| SPX500 | 48 | 0.312 | -0.192 | -9.228 | 14.743 |
| UK100 | 49 | 0.531 | 0.175 | 8.565 | 4.132 |
| US30 | 43 | 0.488 | 0.105 | 4.521 | 6.665 |
| USDCAD | 109 | 0.312 | -0.022 | -2.369 | 17.685 |
| USDCHF | 110 | 0.364 | 0.009 | 0.937 | 18.316 |
| USDJPY | 108 | 0.380 | 0.037 | 4.014 | 15.343 |

## By year

| year | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| 2024 | 414 | 0.394 | 0.129 | 53.423 | 27.457 |
| 2025 | 446 | 0.345 | -0.136 | -60.726 | 65.559 |
| 2026 | 416 | 0.341 | -0.065 | -26.935 | 57.640 |

## By direction

| direction | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| long | 655 | 0.391 | 0.019 | 12.258 | 30.691 |
| short | 621 | 0.327 | -0.075 | -46.496 | 93.092 |

## By exit reason

| exit_reason | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| open_at_end | 3 | 0.333 | 0.673 | 2.018 | 0.379 |
| stop | 254 | 0.000 | -1.024 | -260.1 | 260.1 |
| time | 1 | 1.000 | 3.392 | 3.392 | 0.000 |
| trail_stop | 1,018 | 0.449 | 0.217 | 220.5 | 14.640 |

## By entry hour (UTC)

| entry_hour_utc | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| 0 | 71 | 0.366 | 0.239 | 16.951 | 11.320 |
| 4 | 211 | 0.370 | -0.062 | -13.162 | 21.637 |
| 8 | 197 | 0.381 | 0.087 | 17.171 | 12.461 |
| 12 | 242 | 0.413 | 0.048 | 11.618 | 25.606 |
| 16 | 395 | 0.344 | -0.082 | -32.427 | 44.640 |
| 20 | 160 | 0.275 | -0.215 | -34.390 | 39.697 |

## Monte Carlo (1000 runs)

| | p50 | p95 |
|---|---|---|
| Max drawdown, shuffled order (R) | 63.4 | 87.5 |
| Max drawdown, bootstrap (R) | 65.5 | 125.9 |

Bootstrap total R: p5 -105.7, p50 -35.0, p95 +38.4. Probability the edge is actually negative: **78%**.

---

_Backtests use mid/bid prices from free feeds, one position per instrument, no overnight financing, no margin limits. They are research, not a forecast and not advice._