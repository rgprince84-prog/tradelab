# ema_pullback 4h

**Parameters:** ema_fast=20, ema_mid=50, ema_slow=200, pullback_bars=3, rsi_max=70, sl_atr_buffer=0.5, rr=2.0, max_bars=48

**Costs modelled:** spread per instrument (config), slippage 0.2 pips/pts per side, commission 0.0 GBP/round trip, same-bar SL+TP → pessimistic.  
**Sizing:** 1.0% of GBP 10,000 per trade, fixed.

## Headline

| Metric | Value |
|---|---|
| Trades | 1,367 |
| Win rate | 38.4% |
| Expectancy (R) | 0.015 |
| Profit factor | 1.025 |
| Payoff ratio | 1.644 |
| Total R | 21.063 |
| Return % | 21.063 |
| Max drawdown (R) | 73.907 |
| Max drawdown % | 73.907 |
| Sharpe (daily) | 0.231 |
| t-stat of mean R | 0.427 |
| Avg bars held | 19.539 |
| Max consecutive losses | 14 |
| Trades / month | 40.127 |
| First trade | 2024-02-22 |
| Last trade | 2026-12-25 |

![equity](equity.png)

![R distribution](r_distribution.png)

## By instrument

| instrument | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| AUDUSD | 112 | 0.375 | -0.022 | -2.490 | 19.692 |
| EURGBP | 110 | 0.318 | -0.172 | -18.958 | 20.986 |
| EURJPY | 131 | 0.351 | -0.038 | -5.021 | 20.934 |
| EURUSD | 129 | 0.403 | 0.078 | 10.079 | 16.048 |
| GBPJPY | 130 | 0.323 | -0.155 | -20.116 | 30.897 |
| GBPUSD | 122 | 0.361 | -0.016 | -1.913 | 11.291 |
| GER40 | 62 | 0.323 | -0.121 | -7.513 | 12.648 |
| JPN225 | 39 | 0.513 | 0.397 | 15.487 | 7.203 |
| NAS100 | 36 | 0.528 | 0.282 | 10.158 | 3.652 |
| SPX500 | 43 | 0.442 | 0.133 | 5.700 | 7.156 |
| UK100 | 57 | 0.421 | 0.169 | 9.638 | 11.113 |
| US30 | 43 | 0.419 | 0.116 | 4.999 | 4.939 |
| USDCAD | 108 | 0.389 | 0.045 | 4.867 | 9.549 |
| USDCHF | 123 | 0.423 | 0.080 | 9.861 | 30.088 |
| USDJPY | 122 | 0.410 | 0.052 | 6.285 | 10.680 |

## By year

| year | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| 2024 | 411 | 0.399 | 0.069 | 28.399 | 27.754 |
| 2025 | 479 | 0.405 | 0.072 | 34.414 | 19.652 |
| 2026 | 477 | 0.350 | -0.088 | -41.750 | 73.907 |

## By direction

| direction | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| long | 852 | 0.397 | 0.031 | 26.053 | 40.302 |
| short | 515 | 0.363 | -0.010 | -4.990 | 62.057 |

## By exit reason

| exit_reason | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| open_at_end | 3 | 0.667 | 0.164 | 0.491 | 0.123 |
| stop | 791 | 0.000 | -1.024 | -809.8 | 809.8 |
| target | 368 | 1.000 | 1.989 | 731.9 | 0.000 |
| time | 205 | 0.756 | 0.480 | 98.470 | 2.611 |

## By entry hour (UTC)

| entry_hour_utc | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| 0 | 100 | 0.290 | -0.203 | -20.266 | 25.476 |
| 4 | 246 | 0.415 | 0.120 | 29.556 | 18.092 |
| 8 | 226 | 0.332 | -0.122 | -27.476 | 36.541 |
| 12 | 265 | 0.400 | 0.092 | 24.402 | 17.311 |
| 16 | 403 | 0.409 | 0.062 | 25.040 | 26.176 |
| 20 | 127 | 0.378 | -0.080 | -10.192 | 18.069 |

## Monte Carlo (1000 runs)

| | p50 | p95 |
|---|---|---|
| Max drawdown, shuffled order (R) | 46.7 | 72.6 |
| Max drawdown, bootstrap (R) | 47.4 | 95.2 |

Bootstrap total R: p5 -65.4, p50 +18.7, p95 +104.5. Probability the edge is actually negative: **36%**.

---

_Backtests use mid/bid prices from free feeds, one position per instrument, no overnight financing, no margin limits. They are research, not a forecast and not advice._