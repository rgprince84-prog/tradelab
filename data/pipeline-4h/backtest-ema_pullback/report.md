# ema_pullback 4h

**Parameters:** ema_fast=20, ema_mid=50, ema_slow=200, pullback_bars=3, rsi_max=70, sl_atr_buffer=0.5, rr=2.0, max_bars=48

**Costs modelled:** spread per instrument (config), slippage 0.2 pips/pts per side, commission 0.0 GBP/round trip, same-bar SL+TP → pessimistic.  
**Sizing:** 1.0% of GBP 10,000 per trade, fixed.

## Headline

| Metric | Value |
|---|---|
| Trades | 1,341 |
| Win rate | 38.2% |
| Expectancy (R) | 0.009 |
| Profit factor | 1.014 |
| Payoff ratio | 1.642 |
| Total R | 11.732 |
| Return % | 11.732 |
| Max drawdown (R) | 73.907 |
| Max drawdown % | 73.907 |
| Sharpe (daily) | 0.146 |
| t-stat of mean R | 0.241 |
| Avg bars held | 19.409 |
| Max consecutive losses | 14 |
| Trades / month | 40.177 |
| First trade | 2024-02-22 |
| Last trade | 2026-12-04 |

![equity](equity.png)

![R distribution](r_distribution.png)

## By instrument

| instrument | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| AUDUSD | 111 | 0.369 | -0.035 | -3.912 | 19.692 |
| EURGBP | 107 | 0.327 | -0.156 | -16.657 | 20.141 |
| EURJPY | 130 | 0.346 | -0.044 | -5.693 | 20.934 |
| EURUSD | 128 | 0.398 | 0.063 | 8.062 | 16.048 |
| GBPJPY | 128 | 0.320 | -0.158 | -20.267 | 30.077 |
| GBPUSD | 117 | 0.359 | -0.024 | -2.829 | 11.291 |
| GER40 | 61 | 0.328 | -0.107 | -6.511 | 12.641 |
| JPN225 | 38 | 0.500 | 0.355 | 13.491 | 7.203 |
| NAS100 | 36 | 0.556 | 0.317 | 11.407 | 3.652 |
| SPX500 | 42 | 0.452 | 0.121 | 5.097 | 7.156 |
| UK100 | 56 | 0.411 | 0.137 | 7.645 | 11.113 |
| US30 | 42 | 0.405 | 0.071 | 3.000 | 4.939 |
| USDCAD | 104 | 0.394 | 0.057 | 5.935 | 9.549 |
| USDCHF | 121 | 0.413 | 0.060 | 7.238 | 30.088 |
| USDJPY | 120 | 0.400 | 0.048 | 5.727 | 10.680 |

## By year

| year | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| 2024 | 411 | 0.399 | 0.069 | 28.399 | 26.742 |
| 2025 | 479 | 0.405 | 0.072 | 34.414 | 19.652 |
| 2026 | 451 | 0.341 | -0.113 | -51.080 | 73.907 |

## By direction

| direction | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| long | 842 | 0.394 | 0.027 | 22.948 | 41.321 |
| short | 499 | 0.361 | -0.022 | -11.216 | 62.057 |

## By exit reason

| exit_reason | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| open_at_end | 8 | 0.750 | 0.324 | 2.594 | 0.192 |
| stop | 777 | 0.000 | -1.024 | -795.6 | 795.6 |
| target | 358 | 1.000 | 1.989 | 712.0 | 0.000 |
| time | 198 | 0.747 | 0.468 | 92.701 | 2.611 |

## By entry hour (UTC)

| entry_hour_utc | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| 0 | 97 | 0.289 | -0.220 | -21.333 | 25.476 |
| 4 | 243 | 0.416 | 0.125 | 30.419 | 18.092 |
| 8 | 222 | 0.338 | -0.105 | -23.380 | 32.445 |
| 12 | 263 | 0.395 | 0.084 | 21.998 | 17.311 |
| 16 | 393 | 0.407 | 0.051 | 20.128 | 26.982 |
| 20 | 123 | 0.358 | -0.131 | -16.100 | 18.069 |

## Monte Carlo (1000 runs)

| | p50 | p95 |
|---|---|---|
| Max drawdown, shuffled order (R) | 48.7 | 77.5 |
| Max drawdown, bootstrap (R) | 49.4 | 98.4 |

Bootstrap total R: p5 -69.8, p50 +11.3, p95 +87.3. Probability the edge is actually negative: **42%**.

---

_Backtests use mid/bid prices from free feeds, one position per instrument, no overnight financing, no margin limits. They are research, not a forecast and not advice._