# Track A: Bitcoin volatility

Walk-forward from 2021-01-01 · daily panel from hourly Binance candles · 13 news, sentiment and macro inputs · runtime 10.8 min

QLIKE is the standard loss for variance forecasts (lower is better). The ratio compares each model with HAR; below 1.00 is better. DM p tests whether the difference from HAR is more than chance.

## Next-day realized volatility

| Model | QLIKE | vs HAR | DM p | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 |
|---|---|---|---|---|---|---|---|---|---|
| har | 0.4165 | **1.000×** | – | 1.00 | 1.00 | 1.00 | 1.00 | 1.00 | 1.00 |
| har_ext | 0.4141 | **0.994×** | 0.516 | 1.00 | 0.98 | 1.03 | 0.98 | 0.99 | 0.97 |
| ridge | 0.3725 | **0.894×** | 0.000 | 0.98 | 0.93 | 0.88 | 0.84 | 0.91 | 0.86 |
| xgboost | 0.3620 | **0.869×** | 0.000 | 0.99 | 0.97 | 0.84 | 0.83 | 0.87 | 0.77 |
| gru | 0.3812 | **0.915×** | 0.007 | 1.14 | 1.09 | 0.82 | 0.77 | 0.88 | 0.90 |

## Next-7-day realized volatility

| Model | QLIKE | vs HAR | DM p | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 |
|---|---|---|---|---|---|---|---|---|---|
| har | 0.1940 | **1.000×** | – | 1.00 | 1.00 | 1.00 | 1.00 | 1.00 | 1.00 |
| har_ext | 0.1920 | **0.990×** | 0.173 | 1.00 | 1.00 | 0.99 | 0.99 | 0.99 | 0.95 |
| ridge | 0.1952 | **1.006×** | 0.884 | 1.38 | 1.00 | 0.76 | 0.97 | 0.98 | 1.11 |
| xgboost | 0.2075 | **1.070×** | 0.203 | 1.37 | 1.17 | 0.77 | 1.21 | 1.08 | 0.93 |
| gru | 0.2169 | **1.118×** | 0.027 | 1.45 | 1.22 | 0.82 | 1.15 | 1.11 | 1.05 |

## Volatility-targeted Bitcoin holding

Each day the position is set to 50% ÷ forecast annualized volatility, capped at 100% (no leverage), with 0.10% cost per unit traded.

| Forecast used | Annual return | Volatility | Sharpe | Max drawdown | Average position | Meets A3 |
|---|---|---|---|---|---|---|
| buy_and_hold | +7.7% | +57% | 0.42 | -77% | 100% | – |
| trailing_30d_vol | +5.2% | +47% | 0.34 | -74% | 88% | no |
| har | +2.4% | +44% | 0.27 | -70% | 86% | no |
| har_ext | +2.1% | +44% | 0.27 | -70% | 86% | no |
| ridge | +3.2% | +44% | 0.29 | -70% | 87% | no |
| xgboost | +1.2% | +44% | 0.25 | -72% | 87% | no |
| gru | +3.4% | +44% | 0.30 | -68% | 87% | no |

## Scorecard

| ID | Outcome | Result | Pass |
|---|---|---|---|
| A1 | Next-day realized volatility | best challenger xgboost: QLIKE 0.869× HAR, DM p 0.000; passing: ridge, xgboost, gru | PASS |
| A2 | Next-7-day realized volatility | best challenger har_ext: QLIKE 0.990× HAR, DM p 0.173 | fail |
| A3 | Volatility-targeted Bitcoin (HAR forecast, primary) | Sharpe 0.27 vs 0.42 buy-and-hold; max drawdown -70% vs -77% | fail |
