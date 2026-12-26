# bb_mean_reversion 1h

**Parameters:** period=20, std=2.0, adx_max=20, sl_atr_buffer=0.5, max_bars=30

**Costs modelled:** spread per instrument (config), slippage 0.2 pips/pts per side, commission 0.0 GBP/round trip, same-bar SL+TP → pessimistic.  
**Sizing:** 1.0% of GBP 10,000 per trade, fixed.

## Headline

| Metric | Value |
|---|---|
| Trades | 3,096 |
| Win rate | 53.5% |
| Expectancy (R) | -0.087 |
| Profit factor | 0.825 |
| Payoff ratio | 0.718 |
| Total R | -268.3 |
| Return % | -268.3 |
| Max drawdown (R) | 272.2 |
| Max drawdown % | 272.2 |
| Sharpe (daily) | -2.286 |
| t-stat of mean R | -4.430 |
| Avg bars held | 4.243 |
| Max consecutive losses | 15 |
| Trades / month | 86.939 |
| First trade | 2024-01-05 |
| Last trade | 2026-12-25 |

> Return below -100%: with fixed-size risk this strategy would have emptied the account. Read the R figures; the % is just arithmetic.

![equity](equity.png)

![R distribution](r_distribution.png)

## By instrument

| instrument | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| AUDUSD | 311 | 0.505 | -0.142 | -44.009 | 48.911 |
| EURGBP | 307 | 0.609 | -0.006 | -1.793 | 13.749 |
| EURJPY | 292 | 0.551 | -0.020 | -5.976 | 25.934 |
| EURUSD | 292 | 0.483 | -0.149 | -43.377 | 47.130 |
| GBPJPY | 321 | 0.567 | -0.049 | -15.667 | 30.566 |
| GBPUSD | 284 | 0.525 | -0.042 | -11.969 | 35.851 |
| GER40 | 93 | 0.387 | -0.312 | -29.038 | 32.768 |
| JPN225 | 38 | 0.342 | -0.364 | -13.826 | 15.307 |
| NAS100 | 51 | 0.451 | -0.334 | -17.055 | 20.180 |
| SPX500 | 48 | 0.458 | -0.295 | -14.147 | 16.928 |
| UK100 | 82 | 0.512 | -0.004 | -0.316 | 13.986 |
| US30 | 76 | 0.421 | -0.143 | -10.844 | 18.922 |
| USDCAD | 284 | 0.606 | -0.047 | -13.341 | 23.095 |
| USDCHF | 339 | 0.572 | -0.081 | -27.613 | 31.339 |
| USDJPY | 278 | 0.518 | -0.069 | -19.304 | 25.747 |

## By year

| year | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| 2024 | 1,027 | 0.547 | -0.095 | -97.075 | 101.7 |
| 2025 | 1,065 | 0.529 | -0.087 | -92.349 | 114.5 |
| 2026 | 1,004 | 0.528 | -0.079 | -78.851 | 93.332 |

## By direction

| direction | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| long | 1,374 | 0.548 | -0.078 | -106.7 | 114.2 |
| short | 1,722 | 0.524 | -0.094 | -161.5 | 182.4 |

## By exit reason

| exit_reason | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| stop | 1,404 | 0.000 | -1.090 | -1,530.9 | 1,530.9 |
| target | 1,677 | 0.981 | 0.751 | 1,259.5 | 0.068 |
| time | 15 | 0.667 | 0.212 | 3.180 | 0.688 |

## By entry hour (UTC)

| entry_hour_utc | trades | win_rate | expectancy_R | total_R | max_dd_R |
|---|---|---|---|---|---|
| 0 | 28 | 0.607 | -0.081 | -2.255 | 3.145 |
| 1 | 33 | 0.606 | -0.010 | -0.325 | 4.522 |
| 2 | 76 | 0.553 | -0.044 | -3.379 | 13.645 |
| 3 | 113 | 0.487 | -0.126 | -14.272 | 22.436 |
| 4 | 88 | 0.455 | -0.174 | -15.291 | 18.214 |
| 5 | 60 | 0.350 | -0.325 | -19.490 | 23.798 |
| 6 | 76 | 0.461 | -0.069 | -5.247 | 16.158 |
| 7 | 95 | 0.516 | -0.182 | -17.267 | 21.078 |
| 8 | 112 | 0.598 | -0.088 | -9.903 | 20.658 |
| 9 | 175 | 0.617 | -0.043 | -7.448 | 14.067 |
| 10 | 214 | 0.547 | -0.100 | -21.368 | 29.818 |
| 11 | 222 | 0.523 | -0.136 | -30.104 | 40.245 |
| 12 | 196 | 0.520 | -0.040 | -7.912 | 24.035 |
| 13 | 168 | 0.524 | -0.157 | -26.318 | 26.501 |
| 14 | 206 | 0.573 | -0.126 | -25.880 | 32.379 |
| 15 | 235 | 0.583 | -0.048 | -11.269 | 17.294 |
| 16 | 240 | 0.554 | -0.108 | -25.829 | 38.904 |
| 17 | 239 | 0.540 | -0.049 | -11.694 | 25.631 |
| 18 | 162 | 0.500 | -0.157 | -25.370 | 41.162 |
| 19 | 120 | 0.492 | -0.066 | -7.980 | 12.757 |
| 20 | 83 | 0.602 | 0.170 | 14.080 | 6.528 |
| 21 | 80 | 0.450 | 0.031 | 2.505 | 11.615 |
| 22 | 49 | 0.408 | 0.058 | 2.853 | 9.836 |
| 23 | 26 | 0.577 | 0.034 | 0.889 | 4.979 |

## Monte Carlo (1000 runs)

| | p50 | p95 |
|---|---|---|
| Max drawdown, shuffled order (R) | 278.3 | 297.4 |
| Max drawdown, bootstrap (R) | 279.4 | 373.9 |

Bootstrap total R: p5 -364.2, p50 -269.7, p95 -174.7. Probability the edge is actually negative: **100%**.

---

_Backtests use mid/bid prices from free feeds, one position per instrument, no overnight financing, no margin limits. They are research, not a forecast and not advice._