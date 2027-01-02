# donchian_breakout 4h

**Parameters:** lookback=20, adx_min=20, sl_atr=2.0, trail_atr=2.0, rr=None, max_bars=200

**Costs modelled:** spread per instrument (config), slippage 0.2 pips/pts per side, commission 0.0 GBP/round trip, same-bar SL+TP → pessimistic.  
**Sizing:** 1.0% of GBP 10,000 per trade, fixed.

## Headline

| Metric | Value |
|---|---|
| Trades | 1,311 |
| Win rate | 36.3% |
| Expectancy (R) | -0.025 |
| Profit factor | 0.946 |
| Payoff ratio | 1.659 |
| Total R | -32.458 |
| Return % | -32.458 |
| Max drawdown (R) | 113.2 |
| Max drawdown % | 113.2 |
| Sharpe (daily) | -0.300 |
| t-stat of mean R | -0.746 |
| Avg bars held | 13.828 |
| Max consecutive losses | 15 |
| Trades / month | 36.445 |
| First trade | 2024-01-02 |
| Last trade | 2027-01-01 |

![equity](equity.png)

![R distribution](r_distribution.png)

## By instrument

| instrument | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| AUDUSD | 120 | 0.325 | -0.069 | -8.291 | 18.941 |
| EURGBP | 111 | 0.225 | -0.225 | -24.923 | 26.240 |
| EURJPY | 104 | 0.413 | 0.058 | 6.065 | 10.272 |
| EURUSD | 116 | 0.345 | -0.052 | -6.040 | 8.024 |
| GBPJPY | 110 | 0.373 | -0.059 | -6.447 | 19.514 |
| GBPUSD | 112 | 0.429 | 0.116 | 12.954 | 7.709 |
| GER40 | 54 | 0.426 | 0.029 | 1.581 | 13.536 |
| JPN225 | 44 | 0.386 | -0.064 | -2.799 | 12.009 |
| NAS100 | 56 | 0.286 | -0.173 | -9.696 | 11.665 |
| SPX500 | 51 | 0.314 | -0.193 | -9.825 | 14.743 |
| UK100 | 51 | 0.549 | 0.186 | 9.498 | 4.132 |
| US30 | 46 | 0.478 | 0.106 | 4.862 | 6.665 |
| USDCAD | 112 | 0.312 | -0.028 | -3.156 | 17.685 |
| USDCHF | 112 | 0.366 | 0.011 | 1.282 | 18.291 |
| USDJPY | 112 | 0.375 | 0.022 | 2.476 | 16.881 |

## By year

| year | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| 2024 | 414 | 0.394 | 0.129 | 53.423 | 27.928 |
| 2025 | 446 | 0.345 | -0.136 | -60.726 | 65.559 |
| 2026 | 445 | 0.348 | -0.063 | -28.190 | 58.531 |
| 2027 | 6 | 0.667 | 0.506 | 3.035 | 0.832 |

## By direction

| direction | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| long | 672 | 0.391 | 0.014 | 9.546 | 30.691 |
| short | 639 | 0.333 | -0.066 | -42.004 | 92.991 |

## By exit reason

| exit_reason | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| open_at_end | 11 | 0.545 | 0.443 | 4.878 | 0.945 |
| stop | 260 | 0.000 | -1.024 | -266.2 | 266.2 |
| time | 1 | 1.000 | 3.392 | 3.392 | 0.000 |
| trail_stop | 1,039 | 0.451 | 0.217 | 225.5 | 14.640 |

## By entry hour (UTC)

| entry_hour_utc | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| 0 | 72 | 0.375 | 0.241 | 17.362 | 11.320 |
| 4 | 211 | 0.370 | -0.062 | -13.157 | 21.632 |
| 8 | 201 | 0.388 | 0.096 | 19.277 | 12.461 |
| 12 | 251 | 0.426 | 0.053 | 13.203 | 25.606 |
| 16 | 411 | 0.343 | -0.085 | -34.797 | 45.566 |
| 20 | 165 | 0.273 | -0.208 | -34.346 | 40.808 |

## Monte Carlo (1000 runs)

| | p50 | p95 |
|---|---|---|
| Max drawdown, shuffled order (R) | 62.5 | 87.2 |
| Max drawdown, bootstrap (R) | 62.7 | 120.2 |

Bootstrap total R: p5 -104.9, p50 -32.0, p95 +42.9. Probability the edge is actually negative: **76%**.

---

_Backtests use mid/bid prices from free feeds, one position per instrument, no overnight financing, no margin limits. They are research, not a forecast and not advice._