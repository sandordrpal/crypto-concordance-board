# Track A: Bitcoin volatility

Walk-forward from 2021-01-01 · daily panel from hourly Binance candles · 10 news, sentiment and macro inputs · runtime 10.9 min

QLIKE is the standard loss for variance forecasts (lower is better). The ratio compares each model with HAR; below 1.00 is better. DM p tests whether the difference from HAR is more than chance.

## Next-day realized volatility

| Model | QLIKE | vs HAR | DM p | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 |
|---|---|---|---|---|---|---|---|---|---|
| har | 0.4161 | **1.000×** | – | 1.00 | 1.00 | 1.00 | 1.00 | 1.00 | 1.00 |
| har_ext | 0.4132 | **0.993×** | 0.451 | 1.00 | 0.98 | 1.03 | 0.98 | 0.99 | 0.96 |
| ridge | 0.3681 | **0.885×** | 0.000 | 0.97 | 0.90 | 0.87 | 0.85 | 0.89 | 0.86 |
| xgboost | 0.3595 | **0.864×** | 0.000 | 1.02 | 0.93 | 0.83 | 0.80 | 0.87 | 0.79 |
| gru | 0.3617 | **0.869×** | 0.000 | 1.05 | 0.94 | 0.81 | 0.82 | 0.84 | 0.84 |

## Next-7-day realized volatility

| Model | QLIKE | vs HAR | DM p | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 |
|---|---|---|---|---|---|---|---|---|---|
| har | 0.1991 | **1.000×** | – | 1.00 | 1.00 | 1.00 | 1.00 | 1.00 | 1.00 |
| har_ext | 0.1974 | **0.991×** | 0.268 | 1.00 | 1.00 | 0.99 | 0.99 | 0.99 | 0.97 |
| ridge | 0.2007 | **1.008×** | 0.865 | 1.44 | 0.96 | 0.73 | 1.05 | 0.95 | 1.12 |
| xgboost | 0.2066 | **1.037×** | 0.486 | 1.34 | 1.02 | 0.75 | 1.19 | 1.08 | 1.04 |
| gru | 0.2172 | **1.091×** | 0.124 | 1.23 | 1.06 | 0.74 | 1.68 | 1.08 | 1.06 |

## Volatility-targeted Bitcoin holding

Each day the position is set to 50% ÷ forecast annualized volatility, capped at 100% (no leverage), with 0.10% cost per unit traded.

| Forecast used | Annual return | Volatility | Sharpe | Max drawdown | Average position | Meets A3 |
|---|---|---|---|---|---|---|
| buy_and_hold | +8.2% | +57% | 0.42 | -77% | 100% | – |
| trailing_30d_vol | +5.6% | +47% | 0.35 | -74% | 88% | no |
| har | +2.6% | +44% | 0.28 | -70% | 86% | no |
| har_ext | +2.6% | +44% | 0.28 | -70% | 86% | no |
| ridge | +3.5% | +45% | 0.30 | -70% | 88% | no |
| xgboost | +1.4% | +44% | 0.25 | -71% | 87% | no |
| gru | +4.3% | +44% | 0.32 | -67% | 87% | no |

## Scorecard

| ID | Outcome | Result | Pass |
|---|---|---|---|
| A1 | Next-day realized volatility | best challenger xgboost: QLIKE 0.864× HAR, DM p 0.000; passing: ridge, xgboost, gru | PASS |
| A2 | Next-7-day realized volatility | best challenger har_ext: QLIKE 0.991× HAR, DM p 0.268 | fail |
| A3 | Volatility-targeted Bitcoin (HAR forecast, primary) | Sharpe 0.28 vs 0.42 buy-and-hold; max drawdown -70% vs -77% | fail |
