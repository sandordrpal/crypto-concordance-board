# Track A: Bitcoin volatility

Walk-forward from 2021-01-01 · daily panel from hourly Binance candles · 10 news, sentiment and macro inputs · runtime 12.9 min

QLIKE is the standard loss for variance forecasts (lower is better). The ratio compares each model with HAR; below 1.00 is better. DM p tests whether the difference from HAR is more than chance.

## Next-day realized volatility

| Model | QLIKE | vs HAR | DM p | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 |
|---|---|---|---|---|---|---|---|---|---|
| har | 0.4154 | **1.000×** | – | 1.00 | 1.00 | 1.00 | 1.00 | 1.00 | 1.00 |
| har_ext | 0.4125 | **0.993×** | 0.440 | 1.00 | 0.98 | 1.03 | 0.98 | 0.99 | 0.96 |
| ridge | 0.3708 | **0.893×** | 0.000 | 1.02 | 0.92 | 0.88 | 0.85 | 0.87 | 0.85 |
| xgboost | 0.3662 | **0.881×** | 0.000 | 1.02 | 0.93 | 0.87 | 0.84 | 0.86 | 0.80 |
| gru | 0.3730 | **0.898×** | 0.000 | 1.14 | 1.03 | 0.84 | 0.76 | 0.81 | 0.88 |

## Next-7-day realized volatility

| Model | QLIKE | vs HAR | DM p | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 |
|---|---|---|---|---|---|---|---|---|---|
| har | 0.1987 | **1.000×** | – | 1.00 | 1.00 | 1.00 | 1.00 | 1.00 | 1.00 |
| har_ext | 0.1970 | **0.992×** | 0.277 | 1.00 | 1.00 | 0.99 | 0.99 | 0.99 | 0.97 |
| ridge | 0.2054 | **1.034×** | 0.481 | 1.21 | 1.04 | 0.76 | 1.10 | 0.98 | 1.23 |
| xgboost | 0.2132 | **1.073×** | 0.203 | 1.27 | 1.11 | 0.82 | 1.21 | 1.05 | 1.11 |
| gru | 0.2027 | **1.020×** | 0.664 | 1.32 | 1.05 | 0.69 | 1.05 | 1.03 | 1.12 |

## Volatility-targeted Bitcoin holding

Each day the position is set to 50% ÷ forecast annualized volatility, capped at 100% (no leverage), with 0.10% cost per unit traded.

| Forecast used | Annual return | Volatility | Sharpe | Max drawdown | Average position | Meets A3 |
|---|---|---|---|---|---|---|
| buy_and_hold | +7.7% | +57% | 0.42 | -77% | 100% | – |
| trailing_30d_vol | +5.3% | +47% | 0.34 | -74% | 88% | no |
| har | +2.2% | +44% | 0.27 | -70% | 86% | no |
| har_ext | +2.2% | +44% | 0.27 | -70% | 86% | no |
| ridge | +3.7% | +44% | 0.30 | -69% | 87% | no |
| xgboost | +2.5% | +44% | 0.28 | -70% | 87% | no |
| gru | +3.6% | +44% | 0.30 | -67% | 86% | no |

## Scorecard

| ID | Outcome | Result | Pass |
|---|---|---|---|
| A1 | Next-day realized volatility | best challenger xgboost: QLIKE 0.881× HAR, DM p 0.000; passing: ridge, xgboost, gru | PASS |
| A2 | Next-7-day realized volatility | best challenger har_ext: QLIKE 0.992× HAR, DM p 0.277 | fail |
| A3 | Volatility-targeted Bitcoin (HAR forecast, primary) | Sharpe 0.27 vs 0.42 buy-and-hold; max drawdown -70% vs -77% | fail |
