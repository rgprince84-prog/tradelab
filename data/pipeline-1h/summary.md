# Pipeline run — 1h — 2026-12-26 02:56 UTC

## Scan

| instrument | tf | last_bar_utc | close | trend | regime | adx | rsi | atr | atr_pct | bb_width_pctile | squeeze | donchian_pos | breakout_20 | ema20_dist_atr | pattern | setups | score |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| USDCHF | 1h | 2026-12-25 07:00 | 0.861 | down | trending | 29.700 | 30.900 | 0.001 | 0.135 | 68.000 | False | 0.000 | down | -1.410 |  | ema_pullback:short, donchian_breakout:short | 8.500 |
| USDJPY | 1h | 2026-12-25 08:00 | 161.8 | mixed | ranging | 13.100 | 44.900 | 0.105 | 0.065 | 17.000 | False | 0.260 |  | -0.650 |  | bb_mean_reversion:long | 3.000 |
| JPN225 | 1h | 2026-12-25 06:00 | 60,280.0 | mixed | ranging | 17.500 | 43.400 | 220.0 | 0.365 | 1.000 | True | 0.140 |  | -0.850 | inside_bar |  | 2.500 |
| NAS100 | 1h | 2026-12-24 16:30 | 28,059.9 | up | trending | 42.400 | 71.500 | 129.2 | 0.460 | 50.000 | False | 0.930 |  | 2.530 | bearish_engulfing |  | 2.500 |
| SPX500 | 1h | 2026-12-24 17:30 | 7,432.9 | mixed | trending | 47.700 | 79.200 | 23.070 | 0.310 | 40.000 | False | 0.980 |  | 3.320 | hammer |  | 2.500 |
| UK100 | 1h | 2026-12-24 12:00 | 10,946.3 | up | trending | 47.700 | 74.200 | 22.590 | 0.206 | 72.000 | False | 0.950 |  | 2.830 | shooting_star |  | 2.500 |
| US30 | 1h | 2026-12-24 17:30 | 50,536.2 | mixed | trending | 48.100 | 81.600 | 137.8 | 0.273 | 52.000 | False | 0.980 |  | 3.700 | inside_bar |  | 2.500 |
| USDCAD | 1h | 2026-12-25 23:00 | 1.434 | down | weak_trend | 20.200 | 47.700 | 0.001 | 0.035 | 1.000 | True | 0.420 |  | -0.060 |  |  | 2.500 |
| AUDUSD | 1h | 2026-12-25 23:00 | 0.653 | up | trending | 38.200 | 61.500 | 0.000 | 0.021 | 1.000 | True | 1.000 |  | 1.020 |  |  | 2.000 |
| EURUSD | 1h | 2026-12-25 22:00 | 1.070 | mixed | trending | 27.800 | 51.500 | 0.001 | 0.067 | 1.000 | True | 0.430 |  | -0.060 |  |  | 2.000 |
| GBPUSD | 1h | 2026-12-25 22:00 | 1.280 | mixed | weak_trend | 21.000 | 57.800 | 0.001 | 0.094 | 4.000 | True | 0.480 |  | 0.910 |  |  | 1.500 |
| GER40 | 1h | 2026-12-23 16:00 | 26,314.4 | up | trending | 48.100 | 71.000 | 86.890 | 0.330 | 72.000 | False | 0.850 |  | 2.460 |  |  | 1.500 |
| EURJPY | 1h | 2026-12-25 21:00 | 172.8 | down | trending | 36.500 | 36.400 | 0.106 | 0.061 | 64.000 | False | 0.100 |  | -0.800 |  |  | 0.500 |
| EURGBP | 1h | 2026-12-25 10:00 | 0.836 | mixed | ranging | 17.900 | 39.200 | 0.001 | 0.081 | 36.000 | False | 0.160 |  | -1.060 |  |  | 0.000 |
| GBPJPY | 1h | 2026-12-25 22:00 | 207.2 | mixed | weak_trend | 21.100 | 59.100 | 0.374 | 0.180 | 68.000 | False | 0.760 |  | 0.870 |  |  | 0.000 |

## Setups

| instrument | tf | strategy | direction | signal_bar_utc | fresh | bars_ago | ref_price | stop | target | stop_pips | atr | entry_type | note |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| USDCHF | 1h | ema_pullback | short | 2026-12-25 07:00 | True | 0 | 0.861 | 0.864 | 0.855 | 28.800 | 0.001 | market | pullback to EMA20 in down-trend, bearish close |
| USDCHF | 1h | donchian_breakout | short | 2026-12-25 07:00 | True | 0 | 0.861 | 0.863 | n/a | 23.200 | 0.001 | market | close below 20-bar low, ADX>20 |
| USDJPY | 1h | bb_mean_reversion | long | 2026-12-25 08:00 | True | 0 | 161.8 | 161.7 | 161.9 | 13.600 | 0.105 | market | re-entry above lower band, ADX<20 |
| GBPJPY | 1h | bb_mean_reversion | long | 2026-12-25 07:00 | False | 2 | 207.2 | 205.8 | 207.0 | 144.6 | 0.387 | market | re-entry above lower band, ADX<20 |
| GER40 | 1h | donchian_breakout | long | 2026-12-23 14:00 | False | 2 | 26,314.4 | 26,136.0 | n/a | 178.4 | 89.210 | market | close above 20-bar high, ADX>20 |
| NAS100 | 1h | donchian_breakout | long | 2026-12-24 14:30 | False | 2 | 28,059.9 | 27,780.0 | n/a | 279.9 | 140.0 | market | close above 20-bar high, ADX>20 |

## Strategy history (same universe, same timeframe)

- **bb_mean_reversion**: 3096 trades, win 53%, expectancy -0.087R, max DD 272.2R — [report](backtest-bb_mean_reversion/report.md)
- **donchian_breakout**: 4887 trades, win 33%, expectancy -0.095R, max DD 498.0R — [report](backtest-donchian_breakout/report.md)
- **ema_pullback**: 5108 trades, win 35%, expectancy -0.093R, max DD 504.3R — [report](backtest-ema_pullback/report.md)

## Plans

```
USDCHF SHORT  (1h, as of 2026-12-25 07:00 UTC)  — ema_pullback
  entry   0.8611  (expected fill 0.86101, market)
  stop    0.86398  (29.7 pips, 2.57 ATR)
  targets 1R=0.85803  2R=0.85506  3R=0.85208  custom=0.85534  custom_R=1.9
  size    37,093 units of base currency = 0.37 lots  risking GBP 100.00
  costs   1.9 pips round trip = 6.4% of 1R
  context trend=down adx=29.7 rsi=30.9
  history 5108 trades, win 35%, expectancy -0.09R, max DD 504.3R  (t-stat -5.1)
          USDCHF alone: 462 trades, expectancy -0.19R
  ! This strategy has not been profitable after costs on this universe/timeframe. The setup is information, not a trade.
  why     pullback to EMA20 in down-trend, bearish close
```

```
USDCHF SHORT  (1h, as of 2026-12-25 07:00 UTC)  — donchian_breakout
  entry   0.8611  (expected fill 0.86101, market)
  stop    0.86342  (24.1 pips, 2.08 ATR)
  targets 1R=0.85859  2R=0.85618  3R=0.85376
  size    45,694 units of base currency = 0.46 lots  risking GBP 100.00
  costs   1.9 pips round trip = 7.9% of 1R
  context trend=down adx=29.7 rsi=30.9
  history 4887 trades, win 33%, expectancy -0.09R, max DD 498.0R  (t-stat -5.3)
          USDCHF alone: 429 trades, expectancy -0.16R
  ! This strategy has not been profitable after costs on this universe/timeframe. The setup is information, not a trade.
  why     close below 20-bar low, ADX>20
```

```
USDJPY LONG  (1h, as of 2026-12-25 08:00 UTC)  — bb_mean_reversion
  entry   161.8  (expected fill 161.807, market)
  stop    161.664  (14.3 pips, 1.36 ATR)
  targets 1R=161.95  2R=162.093  3R=162.236  custom=161.888  custom_R=0.57
  size    144,241 units of base currency = 1.44 lots  risking GBP 100.00
  costs   1.4 pips round trip = 9.8% of 1R
  context trend=up adx=13.1 rsi=44.9
  history 3096 trades, win 53%, expectancy -0.09R, max DD 272.2R  (t-stat -4.4)
          USDJPY alone: 278 trades, expectancy -0.07R
  ! This strategy has not been profitable after costs on this universe/timeframe. The setup is information, not a trade.
  why     re-entry above lower band, ADX<20
```
