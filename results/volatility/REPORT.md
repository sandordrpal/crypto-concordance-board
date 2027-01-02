# Track A: Bitcoin volatility

Walk-forward from 2021-01-01 · daily panel from hourly Binance candles · 11 news, sentiment and macro inputs · runtime 9.8 min

QLIKE is the standard loss for variance forecasts (lower is better). The ratio compares each model with HAR; below 1.00 is better. DM p tests whether the difference from HAR is more than chance.

## Next-day realized volatility

| Model | QLIKE | vs HAR | DM p | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 |
|---|---|---|---|---|---|---|---|---|---|
| har | 0.4145 | **1.000×** | – | 1.00 | 1.00 | 1.00 | 1.00 | 1.00 | 1.00 |
| har_ext | 0.4113 | **0.992×** | 0.385 | 1.00 | 0.98 | 1.03 | 0.98 | 0.99 | 0.96 |
| ridge | 0.3682 | **0.888×** | 0.000 | 0.95 | 0.91 | 0.88 | 0.86 | 0.89 | 0.86 |
| xgboost | 0.3587 | **0.865×** | 0.000 | 1.00 | 0.94 | 0.83 | 0.82 | 0.87 | 0.79 |
| gru | 0.3637 | **0.877×** | 0.000 | 1.01 | 1.02 | 0.85 | 0.79 | 0.82 | 0.82 |

## Next-7-day realized volatility

| Model | QLIKE | vs HAR | DM p | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 |
|---|---|---|---|---|---|---|---|---|---|
| har | 0.1978 | **1.000×** | – | 1.00 | 1.00 | 1.00 | 1.00 | 1.00 | 1.00 |
| har_ext | 0.1962 | **0.992×** | 0.281 | 1.00 | 1.00 | 0.99 | 0.99 | 0.99 | 0.97 |
| ridge | 0.2029 | **1.025×** | 0.593 | 1.41 | 1.06 | 0.71 | 1.05 | 0.97 | 1.11 |
| xgboost | 0.2096 | **1.060×** | 0.271 | 1.38 | 1.10 | 0.74 | 1.21 | 1.12 | 1.01 |
| gru | 0.2070 | **1.046×** | 0.299 | 1.37 | 1.16 | 0.73 | 1.02 | 1.03 | 1.05 |

## Volatility-targeted Bitcoin holding

Each day the position is set to 50% ÷ forecast annualized volatility, capped at 100% (no leverage), with 0.10% cost per unit traded.

| Forecast used | Annual return | Volatility | Sharpe | Max drawdown | Average position | Meets A3 |
|---|---|---|---|---|---|---|
| buy_and_hold | +8.3% | +57% | 0.43 | -77% | 100% | – |
| trailing_30d_vol | +5.7% | +47% | 0.35 | -74% | 88% | no |
| har | +2.7% | +44% | 0.28 | -70% | 86% | no |
| har_ext | +2.6% | +44% | 0.28 | -70% | 86% | no |
| ridge | +3.8% | +44% | 0.31 | -70% | 87% | no |
| xgboost | +2.2% | +44% | 0.27 | -71% | 87% | no |
| gru | +3.8% | +44% | 0.30 | -68% | 87% | no |

## Scorecard

| ID | Outcome | Result | Pass |
|---|---|---|---|
| A1 | Next-day realized volatility | best challenger xgboost: QLIKE 0.865× HAR, DM p 0.000; passing: ridge, xgboost, gru | PASS |
| A2 | Next-7-day realized volatility | best challenger har_ext: QLIKE 0.992× HAR, DM p 0.281 | fail |
| A3 | Volatility-targeted Bitcoin (HAR forecast, primary) | Sharpe 0.28 vs 0.43 buy-and-hold; max drawdown -70% vs -77% | fail |
