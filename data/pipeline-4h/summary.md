# Pipeline run — 4h — 2027-01-02 01:57 UTC

## Scan

| instrument | tf | last_bar_utc | close | trend | regime | adx | rsi | atr | atr_pct | bb_width_pctile | squeeze | donchian_pos | breakout_20 | ema20_dist_atr | pattern | setups | score |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| SPX500 | 4h | 2026-12-31 20:00 | 7,266.9 | down | trending | 25.900 | 44.500 | 41.860 | 0.576 | 6.000 | True | 0.220 |  | -1.220 | hammer |  | 3.000 |
| GER40 | 4h | 2026-12-30 16:00 | 26,585.1 | up | trending | 39.400 | 75.800 | 123.9 | 0.466 | 74.000 | False | 0.950 |  | 3.020 | inside_bar |  | 2.500 |
| JPN225 | 4h | 2026-12-30 04:00 | 61,010.0 | mixed | ranging | 11.300 | 59.400 | 571.0 | 0.937 | 1.000 | True | 0.800 |  | 1.160 | inside_bar |  | 2.500 |
| USDCHF | 4h | 2027-01-01 00:00 | 0.874 | up | weak_trend | 22.100 | 71.800 | 0.002 | 0.227 | 76.000 | False | 0.970 |  | 2.320 | inside_bar |  | 2.000 |
| AUDUSD | 4h | 2027-01-01 20:00 | 0.648 | down | ranging | 18.400 | 41.500 | 0.001 | 0.154 | 1.000 | True | 0.160 |  | -0.740 |  |  | 1.500 |
| EURGBP | 4h | 2027-01-01 20:00 | 0.832 | down | trending | 40.900 | 22.900 | 0.001 | 0.106 | 86.000 | False | 0.000 |  | -2.170 |  |  | 1.500 |
| EURUSD | 4h | 2027-01-01 20:00 | 1.054 | down | trending | 33.100 | 27.100 | 0.002 | 0.170 | 88.000 | False | 0.040 |  | -2.800 |  |  | 1.500 |
| NAS100 | 4h | 2026-12-31 20:00 | 27,270.1 | down | weak_trend | 23.700 | 45.000 | 225.8 | 0.828 | 8.000 | True | 0.220 |  | -1.070 |  |  | 1.500 |
| UK100 | 4h | 2026-12-31 12:00 | 10,954.1 | up | trending | 35.400 | 67.600 | 39.420 | 0.360 | 40.000 | False | 0.900 |  | 1.740 | inside_bar |  | 1.500 |
| US30 | 4h | 2026-12-31 20:00 | 49,529.6 | down | trending | 26.000 | 41.700 | 246.3 | 0.497 | 18.000 | False | 0.220 |  | -1.500 | hammer |  | 1.500 |
| USDJPY | 4h | 2027-01-01 20:00 | 162.6 | up | ranging | 18.100 | 51.600 | 0.179 | 0.110 | 22.000 | False | 0.540 |  | -0.050 |  |  | 1.000 |
| EURJPY | 4h | 2027-01-01 20:00 | 171.6 | down | trending | 26.900 | 31.500 | 0.339 | 0.197 | 94.000 | False | 0.020 |  | -1.960 |  |  | 0.500 |
| GBPJPY | 4h | 2027-01-01 20:00 | 206.3 | down | weak_trend | 23.400 | 42.800 | 0.360 | 0.174 | 31.000 | False | 0.280 |  | -0.590 |  |  | 0.000 |
| GBPUSD | 4h | 2027-01-01 20:00 | 1.268 | down | ranging | 18.400 | 37.500 | 0.002 | 0.179 | 70.000 | False | 0.100 |  | -1.280 |  |  | 0.000 |
| USDCAD | 4h | 2027-01-01 20:00 | 1.446 | up | weak_trend | 24.600 | 67.800 | 0.002 | 0.128 | 44.000 | False | 0.930 |  | 1.480 |  |  | 0.000 |

## Setups

| instrument | tf | strategy | direction | signal_bar_utc | fresh | bars_ago | ref_price | stop | target | stop_pips | atr | entry_type | note |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| GER40 | 4h | donchian_breakout | long | 2026-12-30 08:00 | False | 2 | 26,585.1 | 26,305.2 | n/a | 279.9 | 139.9 | market | close above 20-bar high, ADX>20 |
| NAS100 | 4h | ema_pullback | short | 2026-12-31 12:00 | False | 2 | 27,270.1 | 27,759.1 | 26,292.0 | 489.0 | 232.3 | market | pullback to EMA20 in down-trend, bearish close |
| NAS100 | 4h | donchian_breakout | short | 2026-12-31 12:00 | False | 2 | 27,270.1 | 27,734.8 | n/a | 464.7 | 232.3 | market | close below 20-bar low, ADX>20 |
| SPX500 | 4h | ema_pullback | short | 2026-12-31 12:00 | False | 2 | 7,266.9 | 7,374.9 | 7,051.0 | 108.0 | 42.930 | market | pullback to EMA20 in down-trend, bearish close |
| SPX500 | 4h | donchian_breakout | short | 2026-12-31 12:00 | False | 2 | 7,266.9 | 7,352.8 | n/a | 85.900 | 42.930 | market | close below 20-bar low, ADX>20 |
| US30 | 4h | ema_pullback | short | 2026-12-31 12:00 | False | 2 | 49,529.6 | 50,263.1 | 48,062.7 | 733.5 | 253.8 | market | pullback to EMA20 in down-trend, bearish close |
| US30 | 4h | donchian_breakout | short | 2026-12-31 12:00 | False | 2 | 49,529.6 | 50,037.3 | n/a | 507.6 | 253.8 | market | close below 20-bar low, ADX>20 |

## Strategy history (same universe, same timeframe)

- **donchian_breakout**: 1311 trades, win 36%, expectancy -0.025R, max DD 113.2R — [report](backtest-donchian_breakout/report.md)
- **ema_pullback**: 1380 trades, win 39%, expectancy +0.022R, max DD 72.9R — [report](backtest-ema_pullback/report.md)

## Plans

_No fresh setups on the last closed bar._
