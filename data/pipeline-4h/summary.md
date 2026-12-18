# Pipeline run — 4h — 2026-12-18 23:37 UTC

## Scan

| instrument | tf | last_bar_utc | close | trend | regime | adx | rsi | atr | atr_pct | bb_width_pctile | squeeze | donchian_pos | breakout_20 | ema20_dist_atr | pattern | setups | score |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| GBPJPY | 4h | 2026-12-18 16:00 | 206.7 | down | trending | 49.000 | 43.300 | 0.621 | 0.300 | 56.000 | False | 0.480 |  | -0.330 | inside_bar |  | 2.500 |
| GBPUSD | 4h | 2026-12-18 16:00 | 1.279 | down | trending | 38.800 | 42.400 | 0.003 | 0.241 | 44.000 | False | 0.450 |  | -0.420 | inside_bar |  | 2.500 |
| JPN225 | 4h | 2026-12-18 04:00 | 60,385.0 | mixed | ranging | 13.500 | 58.400 | 844.0 | 1.398 | 9.000 | True | 0.870 |  | 1.300 | inside_bar |  | 2.500 |
| SPX500 | 4h | 2026-12-18 16:00 | 7,298.3 | mixed | trending | 27.600 | 63.700 | 65.490 | 0.897 | 78.000 | False | 0.960 | up | 2.650 |  |  | 2.500 |
| USDJPY | 4h | 2026-12-18 16:00 | 161.7 | up | trending | 32.300 | 50.400 | 0.330 | 0.204 | 69.000 | False | 0.600 |  | -0.000 | inside_bar |  | 2.500 |
| NAS100 | 4h | 2026-12-18 16:00 | 27,772.5 | mixed | ranging | 19.600 | 67.000 | 332.6 | 1.198 | 69.000 | False | 0.980 | up | 3.060 |  |  | 2.000 |
| USDCHF | 4h | 2026-12-18 16:00 | 0.868 | up | weak_trend | 22.200 | 52.200 | 0.003 | 0.302 | 38.000 | False | 0.350 |  | 0.000 | inside_bar |  | 2.000 |
| AUDUSD | 4h | 2026-12-18 16:00 | 0.647 | down | trending | 32.800 | 56.100 | 0.002 | 0.278 | 72.000 | False | 0.930 |  | 1.240 | bullish_engulfing |  | 1.500 |
| EURGBP | 4h | 2026-12-18 16:00 | 0.836 | down | trending | 26.000 | 42.500 | 0.002 | 0.192 | 84.000 | False | 0.120 |  | -0.940 | inside_bar |  | 1.500 |
| EURJPY | 4h | 2026-12-18 16:00 | 172.7 | down | trending | 30.700 | 37.800 | 0.417 | 0.241 | 80.000 | False | 0.160 |  | -1.160 | inside_bar |  | 1.500 |
| EURUSD | 4h | 2026-12-18 16:00 | 1.069 | down | weak_trend | 23.300 | 37.600 | 0.002 | 0.230 | 66.000 | False | 0.190 |  | -1.260 | inside_bar |  | 1.000 |
| USDCAD | 4h | 2026-12-18 16:00 | 1.442 | up | weak_trend | 20.700 | 48.100 | 0.003 | 0.202 | 44.000 | False | 0.270 |  | -0.470 |  |  | 1.000 |
| UK100 | 4h | 2026-12-18 16:00 | 10,707.2 | mixed | trending | 34.000 | 50.100 | 56.110 | 0.524 | 68.000 | False | 0.460 |  | 0.420 |  |  | 0.500 |
| US30 | 4h | 2026-12-18 16:00 | 49,646.6 | down | trending | 27.600 | 56.500 | 383.9 | 0.773 | 67.000 | False | 0.720 |  | 1.640 |  |  | 0.500 |
| GER40 | 4h | 2026-12-18 16:00 | 25,478.1 | mixed | weak_trend | 23.000 | 54.600 | 169.0 | 0.663 | 27.000 | False | 0.620 |  | 1.020 |  |  | 0.000 |

## Setups

| instrument | tf | strategy | direction | signal_bar_utc | fresh | bars_ago | ref_price | stop | target | stop_pips | atr | entry_type | note |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| EURGBP | 4h | ema_pullback | short | 2026-12-18 12:00 | False | 1 | 0.836 | 0.840 | 0.828 | 40.100 | 0.002 | market | pullback to EMA20 in down-trend, bearish close |
| EURUSD | 4h | ema_pullback | short | 2026-12-18 12:00 | False | 1 | 1.069 | 1.076 | 1.054 | 73.400 | 0.003 | market | pullback to EMA20 in down-trend, bearish close |
| SPX500 | 4h | donchian_breakout | long | 2026-12-18 12:00 | False | 1 | 7,298.3 | 7,162.4 | n/a | 135.9 | 67.950 | market | close above 20-bar high, ADX>20 |
| USDCHF | 4h | ema_pullback | long | 2026-12-18 12:00 | False | 1 | 0.868 | 0.863 | 0.877 | 46.500 | 0.003 | market | pullback to EMA20 in up-trend, bullish close |
| USDJPY | 4h | ema_pullback | long | 2026-12-18 12:00 | False | 1 | 161.7 | 160.6 | 163.8 | 106.2 | 0.343 | market | pullback to EMA20 in up-trend, bullish close |
| EURUSD | 4h | ema_pullback | short | 2026-12-18 08:00 | False | 2 | 1.069 | 1.076 | 1.054 | 72.600 | 0.002 | market | pullback to EMA20 in down-trend, bearish close |
| USDCAD | 4h | ema_pullback | long | 2026-12-18 08:00 | False | 2 | 1.442 | 1.439 | 1.448 | 30.200 | 0.003 | market | pullback to EMA20 in up-trend, bullish close |

## Strategy history (same universe, same timeframe)

- **donchian_breakout**: 1290 trades, win 36%, expectancy -0.025R, max DD 114.3R — [report](backtest-donchian_breakout/report.md)
- **ema_pullback**: 1362 trades, win 38%, expectancy +0.018R, max DD 72.9R — [report](backtest-ema_pullback/report.md)

## Plans

_No fresh setups on the last closed bar._
