# Pipeline run — 4h — 2026-12-26 02:56 UTC

## Scan

| instrument | tf | last_bar_utc | close | trend | regime | adx | rsi | atr | atr_pct | bb_width_pctile | squeeze | donchian_pos | breakout_20 | ema20_dist_atr | pattern | setups | score |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| USDCHF | 4h | 2026-12-25 04:00 | 0.861 | mixed | weak_trend | 24.000 | 33.800 | 0.002 | 0.234 | 27.000 | False | 0.000 | down | -1.610 |  | donchian_breakout:short | 5.000 |
| EURGBP | 4h | 2026-12-25 08:00 | 0.836 | down | ranging | 10.300 | 42.600 | 0.001 | 0.134 | 2.000 | True | 0.200 |  | -0.700 |  | ema_pullback:short | 4.500 |
| USDCAD | 4h | 2026-12-25 20:00 | 1.434 | mixed | trending | 26.500 | 39.300 | 0.002 | 0.136 | 13.000 | True | 0.360 |  | -0.680 | hammer |  | 3.000 |
| EURUSD | 4h | 2026-12-25 20:00 | 1.070 | down | ranging | 11.400 | 51.400 | 0.002 | 0.156 | 5.000 | True | 0.690 |  | 0.290 |  |  | 2.500 |
| GER40 | 4h | 2026-12-23 16:00 | 26,314.4 | up | trending | 27.800 | 72.100 | 169.9 | 0.646 | 92.000 | False | 0.940 |  | 3.240 | inside_bar |  | 2.500 |
| SPX500 | 4h | 2026-12-24 16:00 | 7,432.9 | mixed | trending | 31.400 | 70.400 | 47.340 | 0.637 | 87.000 | False | 0.990 |  | 3.020 | hammer |  | 2.500 |
| US30 | 4h | 2026-12-24 16:00 | 50,536.2 | mixed | trending | 27.900 | 68.700 | 274.2 | 0.543 | 73.000 | False | 0.990 | up | 2.960 |  |  | 2.500 |
| USDJPY | 4h | 2026-12-25 08:00 | 161.8 | up | weak_trend | 24.300 | 51.000 | 0.198 | 0.123 | 10.000 | True | 0.650 |  | -0.020 |  |  | 2.500 |
| NAS100 | 4h | 2026-12-24 16:00 | 28,059.9 | mixed | trending | 31.500 | 65.900 | 254.6 | 0.907 | 55.000 | False | 0.980 |  | 2.270 | inside_bar |  | 1.500 |
| UK100 | 4h | 2026-12-24 12:00 | 10,946.3 | up | trending | 28.400 | 68.200 | 50.510 | 0.461 | 84.000 | False | 0.980 |  | 2.820 | shooting_star |  | 1.500 |
| EURJPY | 4h | 2026-12-25 20:00 | 172.8 | down | weak_trend | 23.200 | 43.600 | 0.325 | 0.188 | 20.000 | False | 0.450 |  | -0.470 |  |  | 1.000 |
| AUDUSD | 4h | 2026-12-25 20:00 | 0.653 | mixed | trending | 35.400 | 69.300 | 0.001 | 0.137 | 18.000 | False | 0.770 |  | 1.450 |  |  | 0.500 |
| GBPJPY | 4h | 2026-12-25 20:00 | 207.2 | mixed | trending | 27.800 | 58.900 | 0.549 | 0.265 | 28.000 | False | 0.800 |  | 0.800 |  |  | 0.500 |
| GBPUSD | 4h | 2026-12-25 20:00 | 1.280 | down | ranging | 14.200 | 54.800 | 0.002 | 0.177 | 22.000 | False | 0.720 |  | 0.650 |  |  | 0.000 |
| JPN225 | 4h | 2026-12-25 04:00 | 60,280.0 | mixed | ranging | 12.100 | 52.600 | 654.0 | 1.085 | 28.000 | False | 0.720 |  | 0.220 |  |  | 0.000 |

## Setups

| instrument | tf | strategy | direction | signal_bar_utc | fresh | bars_ago | ref_price | stop | target | stop_pips | atr | entry_type | note |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| EURGBP | 4h | ema_pullback | short | 2026-12-25 08:00 | True | 0 | 0.836 | 0.839 | 0.831 | 25.700 | 0.001 | market | pullback to EMA20 in down-trend, bearish close |
| USDCHF | 4h | donchian_breakout | short | 2026-12-25 04:00 | True | 0 | 0.861 | 0.865 | n/a | 40.300 | 0.002 | market | close below 20-bar low, ADX>20 |
| NAS100 | 4h | donchian_breakout | long | 2026-12-24 12:00 | False | 1 | 28,059.9 | 27,521.8 | n/a | 538.1 | 269.0 | market | close above 20-bar high, ADX>20 |
| UK100 | 4h | donchian_breakout | long | 2026-12-24 08:00 | False | 1 | 10,946.3 | 10,838.4 | n/a | 108.0 | 53.980 | market | close above 20-bar high, ADX>20 |
| GER40 | 4h | donchian_breakout | long | 2026-12-23 08:00 | False | 2 | 26,314.4 | 25,955.2 | n/a | 359.2 | 179.6 | market | close above 20-bar high, ADX>20 |
| SPX500 | 4h | donchian_breakout | long | 2026-12-23 20:00 | False | 2 | 7,432.9 | 7,334.7 | n/a | 98.200 | 49.100 | market | close above 20-bar high, ADX>20 |

## Strategy history (same universe, same timeframe)

- **donchian_breakout**: 1300 trades, win 36%, expectancy -0.023R, max DD 112.3R — [report](backtest-donchian_breakout/report.md)
- **ema_pullback**: 1367 trades, win 38%, expectancy +0.015R, max DD 73.9R — [report](backtest-ema_pullback/report.md)

## Plans

```
EURGBP SHORT  (4h, as of 2026-12-25 08:00 UTC)  — ema_pullback
  entry   0.83606  (expected fill 0.83598, market)
  stop    0.83863  (26.5 pips, 2.36 ATR)
  targets 1R=0.83333  2R=0.83068  3R=0.82803  custom=0.83092  custom_R=1.91
  size    37,736 units of base currency = 0.38 lots  risking GBP 100.00
  costs   1.6 pips round trip = 6.0% of 1R
  context trend=down adx=10.3 rsi=42.6
  history 1367 trades, win 38%, expectancy +0.02R, max DD 73.9R  (t-stat 0.4)
          EURGBP alone: 110 trades, expectancy -0.17R
  why     pullback to EMA20 in down-trend, bearish close
```

```
USDCHF SHORT  (4h, as of 2026-12-25 04:00 UTC)  — donchian_breakout
  entry   0.8611  (expected fill 0.86101, market)
  stop    0.86514  (41.3 pips, 2.05 ATR)
  targets 1R=0.85687  2R=0.85274  3R=0.8486
  size    26,687 units of base currency = 0.27 lots  risking GBP 100.00
  costs   1.9 pips round trip = 4.6% of 1R
  context trend=up adx=24.0 rsi=33.8
  history 1300 trades, win 36%, expectancy -0.02R, max DD 112.3R  (t-stat -0.7)
          USDCHF alone: 111 trades, expectancy +0.02R
  ! This strategy has not been profitable after costs on this universe/timeframe. The setup is information, not a trade.
  ! Short against the EMA50/200 trend on this timeframe.
  why     close below 20-bar low, ADX>20
```
