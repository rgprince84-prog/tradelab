# Pipeline run — 4h — 2026-12-12 11:00 UTC

## Scan

| instrument | tf | last_bar_utc | close | trend | regime | adx | rsi | atr | atr_pct | bb_width_pctile | squeeze | donchian_pos | breakout_20 | ema20_dist_atr | pattern | setups | score |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| JPN225 | 4h | 2026-12-11 04:00 | 57,596.0 | down | ranging | 14.400 | 36.400 | 916.0 | 1.590 | 23.000 | False | 0.010 | down | -2.000 |  | ema_pullback:short | 5.000 |
| USDCAD | 4h | 2026-12-11 20:00 | 1.438 | up | weak_trend | 22.400 | 65.100 | 0.004 | 0.266 | 99.000 | False | 0.840 |  | 1.140 | hammer | ema_pullback:long | 4.000 |
| EURGBP | 4h | 2026-12-11 20:00 | 0.834 | down | ranging | 10.500 | 49.300 | 0.001 | 0.139 | 2.000 | True | 0.460 |  | -0.050 |  |  | 2.500 |
| USDJPY | 4h | 2026-12-11 20:00 | 161.4 | up | weak_trend | 23.900 | 58.100 | 0.325 | 0.201 | 57.000 | False | 0.680 |  | 0.480 | inside_bar |  | 2.000 |
| EURUSD | 4h | 2026-12-11 20:00 | 1.079 | down | trending | 25.400 | 40.100 | 0.003 | 0.269 | 100.0 | False | 0.230 |  | -1.070 | bullish_engulfing |  | 1.500 |
| GER40 | 4h | 2026-12-11 16:00 | 25,271.3 | mixed | trending | 25.300 | 36.200 | 180.3 | 0.713 | 42.000 | False | 0.320 |  | -1.990 | bullish_engulfing |  | 1.500 |
| UK100 | 4h | 2026-12-11 16:00 | 10,780.2 | mixed | trending | 39.700 | 39.800 | 60.090 | 0.557 | 41.000 | False | 0.320 |  | -1.630 | inside_bar |  | 1.500 |
| EURJPY | 4h | 2026-12-11 20:00 | 174.0 | down | ranging | 17.500 | 42.000 | 0.445 | 0.255 | 82.000 | False | 0.250 |  | -0.850 | inside_bar |  | 1.000 |
| GBPJPY | 4h | 2026-12-11 20:00 | 208.6 | down | weak_trend | 20.600 | 41.200 | 0.540 | 0.259 | 82.000 | False | 0.190 |  | -0.800 | bullish_engulfing |  | 1.000 |
| GBPUSD | 4h | 2026-12-11 20:00 | 1.292 | down | weak_trend | 24.800 | 35.900 | 0.003 | 0.237 | 100.0 | False | 0.120 |  | -1.480 | inside_bar |  | 1.000 |
| NAS100 | 4h | 2026-12-11 20:00 | 26,301.6 | down | ranging | 10.400 | 44.700 | 330.8 | 1.258 | 22.000 | False | 0.200 |  | -0.740 | inside_bar |  | 1.000 |
| US30 | 4h | 2026-12-11 20:00 | 48,994.7 | down | weak_trend | 20.200 | 32.900 | 391.8 | 0.800 | 82.000 | False | 0.010 |  | -2.580 | shooting_star |  | 1.000 |
| AUDUSD | 4h | 2026-12-11 20:00 | 0.653 | down | trending | 34.100 | 40.700 | 0.002 | 0.357 | 100.0 | False | 0.310 |  | -0.970 |  |  | 0.500 |
| SPX500 | 4h | 2026-12-11 20:00 | 7,065.3 | down | trending | 25.000 | 37.000 | 63.200 | 0.895 | 67.000 | False | 0.090 |  | -1.880 |  |  | 0.500 |
| USDCHF | 4h | 2026-12-11 20:00 | 0.863 | up | trending | 26.000 | 63.600 | 0.003 | 0.384 | 93.000 | False | 0.780 |  | 1.210 |  |  | 0.500 |

## Setups

| instrument | tf | strategy | direction | signal_bar_utc | fresh | bars_ago | ref_price | stop | target | stop_pips | atr | entry_type | note |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| JPN225 | 4h | ema_pullback | short | 2026-12-11 04:00 | True | 0 | 57,596.0 | 60,504.0 | 51,779.0 | 2,908.2 | 916.0 | market | pullback to EMA20 in down-trend, bearish close |
| USDCAD | 4h | ema_pullback | long | 2026-12-11 20:00 | True | 0 | 1.438 | 1.431 | 1.452 | 69.100 | 0.004 | market | pullback to EMA20 in up-trend, bullish close |
| EURUSD | 4h | ema_pullback | short | 2026-12-11 16:00 | False | 1 | 1.079 | 1.087 | 1.064 | 76.300 | 0.003 | market | pullback to EMA20 in down-trend, bearish close |
| GBPUSD | 4h | ema_pullback | short | 2026-12-11 16:00 | False | 1 | 1.292 | 1.299 | 1.277 | 71.700 | 0.003 | market | pullback to EMA20 in down-trend, bearish close |
| JPN225 | 4h | ema_pullback | short | 2026-12-11 00:00 | False | 1 | 57,596.0 | 60,920.0 | 50,946.0 | 3,324.9 | 948.0 | market | pullback to EMA20 in down-trend, bearish close |
| USDCHF | 4h | ema_pullback | long | 2026-12-11 16:00 | False | 1 | 0.863 | 0.853 | 0.882 | 95.700 | 0.004 | market | pullback to EMA20 in up-trend, bullish close |
| USDJPY | 4h | ema_pullback | long | 2026-12-11 16:00 | False | 1 | 161.4 | 160.8 | 162.5 | 58.600 | 0.344 | market | pullback to EMA20 in up-trend, bullish close |
| EURGBP | 4h | ema_pullback | short | 2026-12-11 12:00 | False | 2 | 0.834 | 0.837 | 0.829 | 25.400 | 0.001 | market | pullback to EMA20 in down-trend, bearish close |
| EURJPY | 4h | ema_pullback | short | 2026-12-11 12:00 | False | 2 | 174.0 | 175.1 | 172.0 | 103.7 | 0.484 | market | pullback to EMA20 in down-trend, bearish close |
| EURUSD | 4h | ema_pullback | short | 2026-12-11 12:00 | False | 2 | 1.079 | 1.087 | 1.064 | 76.800 | 0.003 | market | pullback to EMA20 in down-trend, bearish close |
| GBPJPY | 4h | ema_pullback | short | 2026-12-11 12:00 | False | 2 | 208.6 | 209.4 | 206.9 | 83.100 | 0.577 | market | pullback to EMA20 in down-trend, bearish close |
| GER40 | 4h | donchian_breakout | short | 2026-12-11 08:00 | False | 2 | 25,271.3 | 25,649.0 | n/a | 377.7 | 188.9 | market | close below 20-bar low, ADX>20 |
| UK100 | 4h | donchian_breakout | short | 2026-12-11 08:00 | False | 2 | 10,780.2 | 10,904.5 | n/a | 124.2 | 62.110 | market | close below 20-bar low, ADX>20 |
| US30 | 4h | bb_mean_reversion | long | 2026-12-11 12:00 | False | 2 | 48,994.7 | 48,767.2 | 50,467.8 | 227.5 | 403.5 | market | re-entry above lower band, ADX<20 |
| USDCHF | 4h | ema_pullback | long | 2026-12-11 12:00 | False | 2 | 0.863 | 0.853 | 0.882 | 96.100 | 0.004 | market | pullback to EMA20 in up-trend, bullish close |

## Strategy history (same universe, same timeframe)

- **bb_mean_reversion**: 858 trades, win 51%, expectancy -0.018R, max DD 59.2R — [report](backtest-bb_mean_reversion/report.md)
- **donchian_breakout**: 1280 trades, win 36%, expectancy -0.028R, max DD 113.2R — [report](backtest-donchian_breakout/report.md)
- **ema_pullback**: 1357 trades, win 38%, expectancy +0.015R, max DD 72.9R — [report](backtest-ema_pullback/report.md)

## Plans

```
JPN225 SHORT  (4h, as of 2026-12-11 04:00 UTC)  — ema_pullback
  entry   57596.0  (expected fill 57590.0, market)
  stop    60504.0  (2913.7 pts, 3.18 ATR)
  targets 1R=54677.0  2R=51763.0  3R=48849.0  custom=51779.0  custom_R=1.99
  size    7.16 JPY per index point  risking GBP 100.00
  costs   10.4 pts round trip = 0.4% of 1R
  context trend=down adx=14.4 rsi=36.4
  history 1357 trades, win 38%, expectancy +0.02R, max DD 72.9R  (t-stat 0.4)
          JPN225 alone: 39 trades, expectancy +0.39R
  why     pullback to EMA20 in down-trend, bearish close
```

```
USDCAD LONG  (4h, as of 2026-12-11 20:00 UTC)  — ema_pullback
  entry   1.4382  (expected fill 1.43829, market)
  stop    1.43129  (70.0 pips, 1.83 ATR)
  targets 1R=1.4453  2R=1.4523  3R=1.45931  custom=1.45202  custom_R=1.96
  size    26,559 units of base currency = 0.27 lots  risking GBP 100.00
  costs   1.9 pips round trip = 2.7% of 1R
  context trend=up adx=22.4 rsi=65.1
  history 1357 trades, win 38%, expectancy +0.02R, max DD 72.9R  (t-stat 0.4)
          USDCAD alone: 106 trades, expectancy +0.06R
  why     pullback to EMA20 in up-trend, bullish close
```
