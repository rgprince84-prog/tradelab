# Pipeline run — 4h — 2026-12-04 23:52 UTC

## Scan

| instrument | tf | last_bar_utc | close | trend | regime | adx | rsi | atr | atr_pct | bb_width_pctile | squeeze | donchian_pos | breakout_20 | ema20_dist_atr | pattern | setups | score |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| US30 | 4h | 2026-12-04 16:00 | 50,678.6 | down | ranging | 13.500 | 48.100 | 355.5 | 0.701 | 57.000 | False | 0.700 |  | -0.410 |  | ema_pullback:short | 4.000 |
| NAS100 | 4h | 2026-12-04 16:00 | 26,817.6 | down | ranging | 13.800 | 46.400 | 380.3 | 1.418 | 76.000 | False | 0.660 |  | -0.730 |  | ema_pullback:short | 3.000 |
| SPX500 | 4h | 2026-12-04 16:00 | 7,275.6 | down | ranging | 13.700 | 44.400 | 65.590 | 0.902 | 68.000 | False | 0.670 |  | -0.920 |  | ema_pullback:short | 3.000 |
| EURJPY | 4h | 2026-12-04 16:00 | 174.0 | down | ranging | 16.100 | 46.800 | 0.417 | 0.240 | 44.000 | False | 0.290 |  | -0.230 | inside_bar |  | 2.000 |
| USDJPY | 4h | 2026-12-04 16:00 | 160.7 | up | weak_trend | 23.500 | 53.700 | 0.363 | 0.226 | 37.000 | False | 0.530 |  | 0.190 | inside_bar |  | 2.000 |
| EURGBP | 4h | 2026-12-04 16:00 | 0.834 | down | ranging | 11.700 | 42.200 | 0.001 | 0.135 | 8.000 | True | 0.310 |  | -0.650 |  |  | 1.500 |
| EURUSD | 4h | 2026-12-04 16:00 | 1.083 | down | trending | 32.500 | 42.200 | 0.002 | 0.201 | 22.000 | False | 0.290 |  | -0.510 | inside_bar |  | 1.500 |
| GBPUSD | 4h | 2026-12-04 16:00 | 1.299 | down | trending | 27.700 | 45.900 | 0.003 | 0.201 | 22.000 | False | 0.480 |  | -0.090 |  |  | 1.500 |
| UK100 | 4h | 2026-12-04 16:00 | 10,983.7 | up | trending | 44.100 | 73.900 | 51.740 | 0.471 | 81.000 | False | 0.920 |  | 2.960 |  |  | 1.500 |
| USDCHF | 4h | 2026-12-04 16:00 | 0.852 | up | trending | 26.400 | 61.500 | 0.003 | 0.325 | 37.000 | False | 0.820 |  | 1.010 | inside_bar |  | 1.500 |
| AUDUSD | 4h | 2026-12-04 16:00 | 0.659 | down | weak_trend | 20.500 | 38.500 | 0.002 | 0.306 | 29.000 | False | 0.280 |  | -1.360 | inside_bar |  | 1.000 |
| GBPJPY | 4h | 2026-12-04 16:00 | 208.8 | down | ranging | 13.100 | 50.700 | 0.531 | 0.254 | 47.000 | False | 0.360 |  | 0.130 |  |  | 1.000 |
| GER40 | 4h | 2026-12-04 16:00 | 25,907.8 | up | weak_trend | 23.400 | 62.700 | 145.4 | 0.561 | 38.000 | False | 0.900 |  | 1.630 | inside_bar |  | 1.000 |
| JPN225 | 4h | 2026-12-04 04:00 | 59,976.0 | down | ranging | 18.900 | 50.400 | 976.0 | 1.627 | 76.000 | False | 0.620 |  | 0.070 |  |  | 1.000 |
| USDCAD | 4h | 2026-12-04 16:00 | 1.421 | mixed | ranging | 17.300 | 37.400 | 0.003 | 0.232 | 53.000 | False | 0.350 |  | -1.280 | inside_bar |  | 1.000 |

## Setups

| instrument | tf | strategy | direction | signal_bar_utc | fresh | bars_ago | ref_price | stop | target | stop_pips | atr | entry_type | note |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| NAS100 | 4h | ema_pullback | short | 2026-12-04 16:00 | True | 0 | 26,817.6 | 27,817.0 | 24,818.7 | 999.4 | 380.3 | market | pullback to EMA20 in down-trend, bearish close |
| SPX500 | 4h | ema_pullback | short | 2026-12-04 16:00 | True | 0 | 7,275.6 | 7,440.5 | 6,945.9 | 164.9 | 65.590 | market | pullback to EMA20 in down-trend, bearish close |
| US30 | 4h | ema_pullback | short | 2026-12-04 16:00 | True | 0 | 50,678.6 | 51,550.3 | 48,935.3 | 871.7 | 355.5 | market | pullback to EMA20 in down-trend, bearish close |
| AUDUSD | 4h | bb_mean_reversion | long | 2026-12-04 12:00 | False | 1 | 0.659 | 0.655 | 0.662 | 39.900 | 0.002 | market | re-entry above lower band, ADX<20 |
| EURGBP | 4h | ema_pullback | short | 2026-12-04 12:00 | False | 1 | 0.834 | 0.837 | 0.827 | 32.100 | 0.001 | market | pullback to EMA20 in down-trend, bearish close |
| NAS100 | 4h | ema_pullback | short | 2026-12-04 12:00 | False | 1 | 26,817.6 | 27,937.6 | 24,577.6 | 1,120.0 | 383.1 | market | pullback to EMA20 in down-trend, bearish close |
| SPX500 | 4h | ema_pullback | short | 2026-12-04 12:00 | False | 1 | 7,275.6 | 7,454.4 | 6,918.1 | 178.8 | 65.200 | market | pullback to EMA20 in down-trend, bearish close |
| GER40 | 4h | donchian_breakout | long | 2026-12-04 08:00 | False | 2 | 25,907.8 | 25,592.0 | n/a | 315.8 | 157.9 | market | close above 20-bar high, ADX>20 |
| UK100 | 4h | donchian_breakout | long | 2026-12-04 08:00 | False | 2 | 10,983.7 | 10,872.5 | n/a | 111.2 | 55.590 | market | close above 20-bar high, ADX>20 |

## Strategy history (same universe, same timeframe)

- **bb_mean_reversion**: 847 trades, win 51%, expectancy -0.020R, max DD 58.9R — [report](backtest-bb_mean_reversion/report.md)
- **donchian_breakout**: 1276 trades, win 36%, expectancy -0.027R, max DD 113.3R — [report](backtest-donchian_breakout/report.md)
- **ema_pullback**: 1341 trades, win 38%, expectancy +0.009R, max DD 73.9R — [report](backtest-ema_pullback/report.md)

## Plans

```
NAS100 SHORT  (4h, as of 2026-12-04 16:00 UTC)  — ema_pullback
  entry   26817.59  (expected fill 26816.64, market)
  stop    27817.01  (1000.4 pts, 2.63 ATR)
  targets 1R=25816.26  2R=24815.89  3R=23815.51  custom=24818.73  custom_R=2.0
  size    0.13 USD per index point  risking GBP 100.00
  costs   1.9 pts round trip = 0.2% of 1R
  context trend=down adx=13.8 rsi=46.4
  history 1341 trades, win 38%, expectancy +0.01R, max DD 73.9R  (t-stat 0.2)
          NAS100 alone: 36 trades, expectancy +0.32R
  why     pullback to EMA20 in down-trend, bearish close
```

```
SPX500 SHORT  (4h, as of 2026-12-04 16:00 UTC)  — ema_pullback
  entry   7275.62  (expected fill 7275.12, market)
  stop    7440.48  (165.4 pts, 2.52 ATR)
  targets 1R=7109.76  2R=6944.4  3R=6779.04  custom=6945.91  custom_R=1.99
  size    0.79 USD per index point  risking GBP 100.00
  costs   1.0 pts round trip = 0.6% of 1R
  context trend=down adx=13.7 rsi=44.4
  history 1341 trades, win 38%, expectancy +0.01R, max DD 73.9R  (t-stat 0.2)
          SPX500 alone: 42 trades, expectancy +0.12R
  why     pullback to EMA20 in down-trend, bearish close
```

```
US30 SHORT  (4h, as of 2026-12-04 16:00 UTC)  — ema_pullback
  entry   50678.62  (expected fill 50677.17, market)
  stop    51550.29  (873.1 pts, 2.46 ATR)
  targets 1R=49804.05  2R=48930.93  3R=48057.81  custom=48935.28  custom_R=2.0
  size    0.15 USD per index point  risking GBP 100.00
  costs   2.9 pts round trip = 0.3% of 1R
  context trend=down adx=13.5 rsi=48.1
  history 1341 trades, win 38%, expectancy +0.01R, max DD 73.9R  (t-stat 0.2)
          US30 alone: 42 trades, expectancy +0.07R
  why     pullback to EMA20 in down-trend, bearish close
```
