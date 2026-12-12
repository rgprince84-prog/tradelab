# Pipeline run — 1h — 2026-12-12 11:00 UTC

## Scan

| instrument | tf | last_bar_utc | close | trend | regime | adx | rsi | atr | atr_pct | bb_width_pctile | squeeze | donchian_pos | breakout_20 | ema20_dist_atr | pattern | setups | score |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| JPN225 | 1h | 2026-12-11 06:00 | 57,596.0 | down | trending | 25.100 | 27.800 | 393.0 | 0.682 | 68.000 | False | 0.010 | down | -3.040 |  | donchian_breakout:short | 6.500 |
| US30 | 1h | 2026-12-11 20:30 | 48,994.7 | down | trending | 34.700 | 27.800 | 227.9 | 0.465 | 84.000 | False | 0.010 |  | -2.580 | shooting_star |  | 2.500 |
| EURGBP | 1h | 2026-12-11 22:00 | 0.834 | down | ranging | 12.900 | 46.800 | 0.001 | 0.077 | 49.000 | False | 0.180 |  | -0.470 | inside_bar |  | 2.000 |
| NAS100 | 1h | 2026-12-11 20:30 | 26,301.6 | down | ranging | 16.600 | 45.300 | 188.2 | 0.716 | 34.000 | False | 0.340 |  | -0.410 | inside_bar |  | 2.000 |
| AUDUSD | 1h | 2026-12-11 23:00 | 0.653 | down | trending | 25.500 | 48.700 | 0.001 | 0.125 | 72.000 | False | 0.710 |  | 0.060 |  |  | 1.500 |
| EURJPY | 1h | 2026-12-11 22:00 | 174.0 | down | trending | 30.000 | 43.900 | 0.202 | 0.116 | 76.000 | False | 0.220 |  | -0.550 | inside_bar |  | 1.500 |
| EURUSD | 1h | 2026-12-11 22:00 | 1.079 | down | trending | 27.100 | 45.400 | 0.001 | 0.111 | 75.000 | False | 0.270 |  | -0.450 |  |  | 1.500 |
| GBPJPY | 1h | 2026-12-11 22:00 | 208.6 | down | trending | 40.600 | 46.000 | 0.256 | 0.123 | 45.000 | False | 0.410 |  | -0.160 |  |  | 1.500 |
| GBPUSD | 1h | 2026-12-11 22:00 | 1.292 | down | trending | 30.300 | 42.300 | 0.001 | 0.101 | 71.000 | False | 0.260 |  | -0.810 | inside_bar |  | 1.500 |
| USDCAD | 1h | 2026-12-11 23:00 | 1.438 | up | trending | 27.300 | 55.000 | 0.002 | 0.128 | 58.000 | False | 0.650 |  | 0.470 |  |  | 1.500 |
| USDJPY | 1h | 2026-12-11 21:00 | 161.4 | up | weak_trend | 23.800 | 51.900 | 0.151 | 0.094 | 45.000 | False | 0.550 |  | 0.160 |  |  | 1.000 |
| GER40 | 1h | 2026-12-11 16:00 | 25,271.3 | down | trending | 26.400 | 40.400 | 126.0 | 0.499 | 98.000 | False | 0.320 |  | -1.220 |  |  | 0.500 |
| SPX500 | 1h | 2026-12-11 20:30 | 7,065.3 | down | trending | 33.500 | 35.400 | 36.850 | 0.522 | 48.000 | False | 0.150 |  | -1.590 |  |  | 0.500 |
| UK100 | 1h | 2026-12-11 16:00 | 10,780.2 | mixed | trending | 27.900 | 39.400 | 39.140 | 0.363 | 98.000 | False | 0.320 |  | -1.300 |  |  | 0.500 |
| USDCHF | 1h | 2026-12-11 23:00 | 0.863 | up | ranging | 15.000 | 57.100 | 0.001 | 0.157 | 75.000 | False | 0.770 |  | 0.920 |  |  | 0.000 |

## Setups

| instrument | tf | strategy | direction | signal_bar_utc | fresh | bars_ago | ref_price | stop | target | stop_pips | atr | entry_type | note |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| JPN225 | 1h | donchian_breakout | short | 2026-12-11 06:00 | True | 0 | 57,596.0 | 58,381.0 | n/a | 785.5 | 393.0 | market | close below 20-bar low, ADX>20 |
| EURGBP | 1h | ema_pullback | short | 2026-12-11 21:00 | False | 1 | 0.834 | 0.835 | 0.832 | 9.800 | 0.001 | market | pullback to EMA20 in down-trend, bearish close |
| NAS100 | 1h | ema_pullback | short | 2026-12-11 19:30 | False | 1 | 26,301.6 | 26,555.5 | 25,793.8 | 253.9 | 194.5 | market | pullback to EMA20 in down-trend, bearish close |
| NAS100 | 1h | ema_pullback | short | 2026-12-11 18:30 | False | 2 | 26,301.6 | 26,595.5 | 25,713.8 | 293.9 | 198.5 | market | pullback to EMA20 in down-trend, bearish close |

## Strategy history (same universe, same timeframe)

- **donchian_breakout**: 4823 trades, win 33%, expectancy -0.096R, max DD 495.1R — [report](backtest-donchian_breakout/report.md)
- **ema_pullback**: 5045 trades, win 35%, expectancy -0.094R, max DD 500.9R — [report](backtest-ema_pullback/report.md)

## Plans

```
JPN225 SHORT  (1h, as of 2026-12-11 06:00 UTC)  — donchian_breakout
  entry   57596.0  (expected fill 57590.0, market)
  stop    58381.0  (790.7 pts, 2.01 ATR)
  targets 1R=56800.0  2R=56009.0  3R=55218.0
  size    26.37 JPY per index point  risking GBP 100.00
  costs   10.4 pts round trip = 1.3% of 1R
  context trend=down adx=25.1 rsi=27.8
  history 4823 trades, win 33%, expectancy -0.10R, max DD 495.1R  (t-stat -5.3)
          JPN225 alone: 163 trades, expectancy +0.14R
  ! This strategy has not been profitable after costs on this universe/timeframe. The setup is information, not a trade.
  ! RSI 28: entering with momentum already stretched.
  why     close below 20-bar low, ADX>20
```
