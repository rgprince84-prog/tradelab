# Pipeline run — 1h — 2026-12-04 23:51 UTC

## Scan

| instrument | tf | last_bar_utc | close | trend | regime | adx | rsi | atr | atr_pct | bb_width_pctile | squeeze | donchian_pos | breakout_20 | ema20_dist_atr | pattern | setups | score |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| US30 | 1h | 2026-12-04 20:30 | 50,766.2 | down | ranging | 16.000 | 42.000 | 175.9 | 0.346 | 25.000 | False | 0.160 |  | -1.190 | inside_bar | bb_mean_reversion:long | 4.000 |
| EURJPY | 1h | 2026-12-04 22:00 | 174.0 | down | weak_trend | 22.700 | 51.400 | 0.183 | 0.105 | 1.000 | True | 0.580 |  | 0.180 | inside_bar |  | 3.500 |
| USDCAD | 1h | 2026-12-04 22:00 | 1.423 | down | trending | 35.000 | 45.500 | 0.002 | 0.145 | 98.000 | False | 0.510 |  | -0.280 | inside_bar |  | 2.500 |
| GER40 | 1h | 2026-12-04 16:00 | 25,907.8 | up | trending | 25.700 | 61.800 | 72.880 | 0.281 | 10.000 | True | 0.720 |  | 0.970 |  |  | 2.000 |
| UK100 | 1h | 2026-12-04 16:00 | 10,983.7 | up | trending | 57.700 | 66.300 | 24.870 | 0.226 | 12.000 | True | 0.680 |  | 1.320 |  |  | 2.000 |
| EURUSD | 1h | 2026-12-04 22:00 | 1.083 | down | trending | 27.900 | 52.800 | 0.001 | 0.097 | 70.000 | False | 0.540 |  | 0.300 |  |  | 1.500 |
| GBPUSD | 1h | 2026-12-04 22:00 | 1.299 | mixed | trending | 34.200 | 56.900 | 0.001 | 0.095 | 100.0 | False | 0.750 |  | 0.780 | inside_bar |  | 1.500 |
| NAS100 | 1h | 2026-12-04 20:30 | 26,895.9 | down | trending | 26.100 | 41.700 | 192.0 | 0.714 | 25.000 | False | 0.110 |  | -1.430 | inside_bar |  | 1.500 |
| AUDUSD | 1h | 2026-12-04 22:00 | 0.659 | down | ranging | 17.800 | 42.800 | 0.001 | 0.140 | 63.000 | False | 0.510 |  | -0.560 | inside_bar |  | 1.000 |
| EURGBP | 1h | 2026-12-04 22:00 | 0.834 | down | ranging | 17.600 | 45.500 | 0.001 | 0.067 | 95.000 | False | 0.180 |  | -0.520 | inside_bar |  | 1.000 |
| GBPJPY | 1h | 2026-12-04 22:00 | 208.7 | mixed | ranging | 17.300 | 54.700 | 0.235 | 0.113 | 32.000 | False | 0.790 |  | 0.470 | inside_bar |  | 1.000 |
| SPX500 | 1h | 2026-12-04 20:30 | 7,297.1 | down | weak_trend | 24.700 | 40.700 | 33.010 | 0.452 | 26.000 | False | 0.180 |  | -1.420 | inside_bar |  | 1.000 |
| USDCHF | 1h | 2026-12-04 21:00 | 0.852 | up | ranging | 17.800 | 52.700 | 0.001 | 0.154 | 32.000 | False | 0.580 |  | 0.210 |  |  | 1.000 |
| JPN225 | 1h | 2026-12-04 06:00 | 59,976.0 | down | trending | 31.300 | 41.400 | 441.0 | 0.736 | 38.000 | False | 0.090 |  | -1.790 |  |  | 0.500 |
| USDJPY | 1h | 2026-12-04 21:00 | 160.7 | mixed | ranging | 19.600 | 48.000 | 0.181 | 0.113 | 51.000 | False | 0.420 |  | -0.170 |  |  | 0.000 |

## Setups

| instrument | tf | strategy | direction | signal_bar_utc | fresh | bars_ago | ref_price | stop | target | stop_pips | atr | entry_type | note |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| US30 | 1h | bb_mean_reversion | long | 2026-12-04 20:30 | True | 0 | 50,766.2 | 50,553.5 | 51,102.2 | 212.7 | 175.9 | market | re-entry above lower band, ADX<20 |
| JPN225 | 1h | ema_pullback | short | 2026-12-04 05:00 | False | 1 | 59,976.0 | 61,244.0 | 57,441.0 | 1,267.6 | 443.0 | market | pullback to EMA20 in down-trend, bearish close |
| JPN225 | 1h | donchian_breakout | short | 2026-12-04 05:00 | False | 1 | 59,976.0 | 60,863.0 | n/a | 886.6 | 443.0 | market | close below 20-bar low, ADX>20 |
| NAS100 | 1h | donchian_breakout | short | 2026-12-04 19:30 | False | 1 | 26,895.9 | 27,291.5 | n/a | 395.6 | 197.8 | market | close below 20-bar low, ADX>20 |
| SPX500 | 1h | donchian_breakout | short | 2026-12-04 19:30 | False | 1 | 7,297.1 | 7,363.6 | n/a | 66.500 | 33.240 | market | close below 20-bar low, ADX>20 |
| US30 | 1h | ema_pullback | short | 2026-12-04 19:30 | False | 1 | 50,766.2 | 51,132.1 | 50,034.4 | 365.9 | 178.0 | market | pullback to EMA20 in down-trend, bearish close |
| USDCHF | 1h | ema_pullback | long | 2026-12-04 20:00 | False | 1 | 0.852 | 0.851 | 0.855 | 15.400 | 0.001 | market | pullback to EMA20 in up-trend, bullish close |

## Strategy history (same universe, same timeframe)

- **bb_mean_reversion**: 3037 trades, win 54%, expectancy -0.085R, max DD 261.9R — [report](backtest-bb_mean_reversion/report.md)
- **donchian_breakout**: 4802 trades, win 32%, expectancy -0.097R, max DD 498.1R — [report](backtest-donchian_breakout/report.md)
- **ema_pullback**: 5012 trades, win 35%, expectancy -0.094R, max DD 504.8R — [report](backtest-ema_pullback/report.md)

## Plans

```
US30 LONG  (1h, as of 2026-12-04 20:30 UTC)  — bb_mean_reversion
  entry   50766.17  (expected fill 50767.62, market)
  stop    50553.52  (214.1 pts, 1.22 ATR)
  targets 1R=50981.72  2R=51195.83  3R=51409.93  custom=51102.16  custom_R=1.56
  size    0.61 USD per index point  risking GBP 100.00
  costs   2.9 pts round trip = 1.4% of 1R
  context trend=down adx=16.0 rsi=42.0
  history 3037 trades, win 54%, expectancy -0.08R, max DD 261.9R  (t-stat -4.3)
          US30 alone: 74 trades, expectancy -0.17R
  ! This strategy has not been profitable after costs on this universe/timeframe. The setup is information, not a trade.
  ! Long against the EMA50/200 trend on this timeframe.
  why     re-entry above lower band, ADX<20
```
