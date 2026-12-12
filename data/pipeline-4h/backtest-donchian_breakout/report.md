# donchian_breakout 4h

**Parameters:** lookback=20, adx_min=20, sl_atr=2.0, trail_atr=2.0, rr=None, max_bars=200

**Costs modelled:** spread per instrument (config), slippage 0.2 pips/pts per side, commission 0.0 GBP/round trip, same-bar SL+TP → pessimistic.  
**Sizing:** 1.0% of GBP 10,000 per trade, fixed.

## Headline

| Metric | Value |
|---|---|
| Trades | 1,280 |
| Win rate | 36.1% |
| Expectancy (R) | -0.028 |
| Profit factor | 0.939 |
| Payoff ratio | 1.662 |
| Total R | -35.989 |
| Return % | -35.989 |
| Max drawdown (R) | 113.2 |
| Max drawdown % | 113.2 |
| Sharpe (daily) | -0.342 |
| t-stat of mean R | -0.833 |
| Avg bars held | 13.838 |
| Max consecutive losses | 15 |
| Trades / month | 36.279 |
| First trade | 2024-01-02 |
| Last trade | 2026-12-11 |

![equity](equity.png)

![R distribution](r_distribution.png)

## By instrument

| instrument | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| AUDUSD | 118 | 0.322 | -0.085 | -9.996 | 18.941 |
| EURGBP | 109 | 0.220 | -0.225 | -24.514 | 26.240 |
| EURJPY | 102 | 0.412 | 0.049 | 5.005 | 10.272 |
| EURUSD | 114 | 0.333 | -0.069 | -7.913 | 8.024 |
| GBPJPY | 107 | 0.374 | -0.046 | -4.954 | 19.514 |
| GBPUSD | 110 | 0.427 | 0.113 | 12.406 | 7.709 |
| GER40 | 53 | 0.396 | -0.019 | -0.997 | 13.536 |
| JPN225 | 44 | 0.386 | -0.064 | -2.799 | 12.009 |
| NAS100 | 54 | 0.296 | -0.155 | -8.352 | 11.665 |
| SPX500 | 48 | 0.312 | -0.192 | -9.224 | 14.743 |
| UK100 | 50 | 0.540 | 0.156 | 7.793 | 4.132 |
| US30 | 43 | 0.488 | 0.105 | 4.521 | 6.665 |
| USDCAD | 109 | 0.312 | -0.022 | -2.364 | 17.685 |
| USDCHF | 110 | 0.373 | 0.022 | 2.395 | 18.291 |
| USDJPY | 109 | 0.376 | 0.028 | 3.004 | 16.353 |

## By year

| year | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| 2024 | 414 | 0.394 | 0.129 | 53.423 | 27.457 |
| 2025 | 446 | 0.345 | -0.136 | -60.726 | 65.559 |
| 2026 | 420 | 0.345 | -0.068 | -28.686 | 58.531 |

## By direction

| direction | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| long | 656 | 0.392 | 0.017 | 11.380 | 30.691 |
| short | 624 | 0.329 | -0.076 | -47.369 | 92.991 |

## By exit reason

| exit_reason | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| open_at_end | 3 | 0.667 | 0.011 | 0.032 | 0.065 |
| stop | 255 | 0.000 | -1.024 | -261.2 | 261.2 |
| time | 1 | 1.000 | 3.392 | 3.392 | 0.000 |
| trail_stop | 1,021 | 0.450 | 0.217 | 221.7 | 14.640 |

## By entry hour (UTC)

| entry_hour_utc | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| 0 | 71 | 0.380 | 0.259 | 18.386 | 11.320 |
| 4 | 211 | 0.370 | -0.062 | -13.157 | 21.632 |
| 8 | 197 | 0.381 | 0.087 | 17.170 | 12.461 |
| 12 | 244 | 0.414 | 0.042 | 10.256 | 25.606 |
| 16 | 397 | 0.345 | -0.086 | -34.281 | 45.566 |
| 20 | 160 | 0.275 | -0.215 | -34.362 | 39.669 |

## Monte Carlo (1000 runs)

| | p50 | p95 |
|---|---|---|
| Max drawdown, shuffled order (R) | 63.8 | 89.8 |
| Max drawdown, bootstrap (R) | 67.5 | 119.1 |

Bootstrap total R: p5 -103.1, p50 -39.0, p95 +35.5. Probability the edge is actually negative: **81%**.

---

_Backtests use mid/bid prices from free feeds, one position per instrument, no overnight financing, no margin limits. They are research, not a forecast and not advice._