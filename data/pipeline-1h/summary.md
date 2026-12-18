# Pipeline run — 1h — 2026-12-18 23:37 UTC

## Scan

| instrument | tf | last_bar_utc | close | trend | regime | adx | rsi | atr | atr_pct | bb_width_pctile | squeeze | donchian_pos | breakout_20 | ema20_dist_atr | pattern | setups | score |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| NAS100 | 1h | 2026-12-18 20:30 | 27,829.2 | mixed | trending | 44.400 | 77.000 | 176.9 | 0.636 | 91.000 | False | 1.000 | up | 3.410 |  | donchian_breakout:long | 6.500 |
| SPX500 | 1h | 2026-12-18 20:30 | 7,302.8 | mixed | trending | 47.200 | 74.200 | 35.440 | 0.485 | 97.000 | False | 0.970 |  | 3.280 | hammer |  | 2.500 |
| UK100 | 1h | 2026-12-18 16:00 | 10,707.2 | mixed | trending | 30.300 | 66.100 | 32.340 | 0.302 | 67.000 | False | 0.980 | up | 2.520 |  |  | 2.500 |
| AUDUSD | 1h | 2026-12-18 22:00 | 0.646 | mixed | trending | 25.300 | 51.500 | 0.001 | 0.109 | 2.000 | True | 0.230 |  | -0.290 |  |  | 2.000 |
| GBPJPY | 1h | 2026-12-18 22:00 | 206.6 | down | ranging | 16.300 | 52.200 | 0.293 | 0.142 | 58.000 | False | 0.690 |  | 0.270 | inside_bar |  | 2.000 |
| GER40 | 1h | 2026-12-18 16:00 | 25,478.1 | mixed | weak_trend | 21.700 | 66.800 | 94.520 | 0.371 | 82.000 | False | 0.990 | up | 2.310 |  |  | 2.000 |
| EURGBP | 1h | 2026-12-18 22:00 | 0.835 | mixed | trending | 33.500 | 31.900 | 0.001 | 0.092 | 100.0 | False | 0.080 |  | -1.780 | inside_bar |  | 1.500 |
| EURUSD | 1h | 2026-12-18 22:00 | 1.067 | down | trending | 28.800 | 33.400 | 0.001 | 0.105 | 92.000 | False | 0.060 |  | -2.200 | inside_bar |  | 1.500 |
| GBPUSD | 1h | 2026-12-18 22:00 | 1.277 | down | ranging | 18.000 | 43.900 | 0.001 | 0.112 | 34.000 | False | 0.110 |  | -0.840 | inside_bar |  | 1.000 |
| USDCAD | 1h | 2026-12-18 22:00 | 1.442 | mixed | ranging | 17.500 | 44.300 | 0.002 | 0.107 | 31.000 | False | 0.410 |  | -0.350 | inside_bar |  | 1.000 |
| USDCHF | 1h | 2026-12-18 21:00 | 0.869 | up | weak_trend | 21.200 | 57.700 | 0.001 | 0.134 | 55.000 | False | 0.820 |  | 0.930 | hammer |  | 1.000 |
| USDJPY | 1h | 2026-12-18 21:00 | 161.8 | up | weak_trend | 22.700 | 58.900 | 0.179 | 0.110 | 88.000 | False | 0.910 |  | 1.120 | inside_bar |  | 1.000 |
| JPN225 | 1h | 2026-12-18 06:00 | 60,385.0 | mixed | trending | 32.800 | 65.600 | 352.0 | 0.583 | 98.000 | False | 0.870 |  | 2.100 |  |  | 0.500 |
| US30 | 1h | 2026-12-18 20:30 | 49,595.7 | mixed | trending | 40.500 | 66.700 | 204.0 | 0.411 | 98.000 | False | 0.890 |  | 2.490 |  |  | 0.500 |
| EURJPY | 1h | 2026-12-18 22:00 | 172.6 | down | weak_trend | 23.800 | 40.200 | 0.218 | 0.126 | 38.000 | False | 0.290 |  | -1.010 |  |  | 0.000 |

## Setups

| instrument | tf | strategy | direction | signal_bar_utc | fresh | bars_ago | ref_price | stop | target | stop_pips | atr | entry_type | note |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| NAS100 | 1h | donchian_breakout | long | 2026-12-18 20:30 | True | 0 | 27,829.2 | 27,475.3 | n/a | 353.9 | 176.9 | market | close above 20-bar high, ADX>20 |
| EURJPY | 1h | donchian_breakout | short | 2026-12-18 21:00 | False | 1 | 172.6 | 173.0 | n/a | 42.800 | 0.214 | market | close below 20-bar low, ADX>20 |
| GBPJPY | 1h | ema_pullback | short | 2026-12-18 21:00 | False | 1 | 206.6 | 206.9 | 206.1 | 26.800 | 0.309 | market | pullback to EMA20 in down-trend, bearish close |
| GBPUSD | 1h | bb_mean_reversion | long | 2026-12-18 21:00 | False | 1 | 1.277 | 1.276 | 1.279 | 13.700 | 0.002 | market | re-entry above lower band, ADX<20 |
| USDCHF | 1h | ema_pullback | long | 2026-12-18 20:00 | False | 1 | 0.869 | 0.867 | 0.873 | 20.200 | 0.001 | market | pullback to EMA20 in up-trend, bullish close |
| USDJPY | 1h | donchian_breakout | long | 2026-12-18 20:00 | False | 1 | 161.8 | 161.4 | n/a | 36.300 | 0.182 | market | close above 20-bar high, ADX>20 |
| EURUSD | 1h | donchian_breakout | short | 2026-12-18 20:00 | False | 2 | 1.067 | 1.070 | n/a | 24.500 | 0.001 | market | close below 20-bar low, ADX>20 |
| GBPUSD | 1h | ema_pullback | short | 2026-12-18 20:00 | False | 2 | 1.277 | 1.280 | 1.272 | 26.100 | 0.002 | market | pullback to EMA20 in down-trend, bearish close |
| GER40 | 1h | donchian_breakout | long | 2026-12-18 14:00 | False | 2 | 25,478.1 | 25,278.1 | n/a | 200.0 | 100.0 | market | close above 20-bar high, ADX>20 |
| UK100 | 1h | donchian_breakout | long | 2026-12-18 14:00 | False | 2 | 10,707.2 | 10,640.4 | n/a | 66.900 | 33.440 | market | close above 20-bar high, ADX>20 |

## Strategy history (same universe, same timeframe)

- **bb_mean_reversion**: 3075 trades, win 53%, expectancy -0.086R, max DD 264.5R — [report](backtest-bb_mean_reversion/report.md)
- **donchian_breakout**: 4868 trades, win 33%, expectancy -0.093R, max DD 494.0R — [report](backtest-donchian_breakout/report.md)
- **ema_pullback**: 5083 trades, win 35%, expectancy -0.091R, max DD 500.9R — [report](backtest-ema_pullback/report.md)

## Plans

```
NAS100 LONG  (1h, as of 2026-12-18 20:30 UTC)  — donchian_breakout
  entry   27829.19  (expected fill 27830.14, market)
  stop    27475.29  (354.8 pts, 2.01 ATR)
  targets 1R=28184.98  2R=28539.83  3R=28894.67
  size    0.36 USD per index point  risking GBP 100.00
  costs   1.9 pts round trip = 0.5% of 1R
  context trend=down adx=44.4 rsi=77.0
  history 4868 trades, win 33%, expectancy -0.09R, max DD 494.0R  (t-stat -5.2)
          NAS100 alone: 159 trades, expectancy +0.02R
  ! This strategy has not been profitable after costs on this universe/timeframe. The setup is information, not a trade.
  ! Long against the EMA50/200 trend on this timeframe.
  ! RSI 77: entering with momentum already stretched.
  why     close above 20-bar high, ADX>20
```
