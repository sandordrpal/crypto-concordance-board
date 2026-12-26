# Track A: Bitcoin volatility

Walk-forward from 2021-01-01 · daily panel from hourly Binance candles · 13 news, sentiment and macro inputs · runtime 13.0 min

QLIKE is the standard loss for variance forecasts (lower is better). The ratio compares each model with HAR; below 1.00 is better. DM p tests whether the difference from HAR is more than chance.

## Next-day realized volatility

| Model | QLIKE | vs HAR | DM p | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 |
|---|---|---|---|---|---|---|---|---|---|
| har | 0.4151 | **1.000×** | – | 1.00 | 1.00 | 1.00 | 1.00 | 1.00 | 1.00 |
| har_ext | 0.4120 | **0.993×** | 0.403 | 1.00 | 0.98 | 1.03 | 0.98 | 0.99 | 0.96 |
| ridge | 0.3714 | **0.895×** | 0.000 | 0.98 | 0.93 | 0.88 | 0.84 | 0.91 | 0.86 |
| xgboost | 0.3608 | **0.869×** | 0.000 | 0.99 | 0.97 | 0.84 | 0.83 | 0.86 | 0.77 |
| gru | 0.3799 | **0.915×** | 0.006 | 1.14 | 1.09 | 0.82 | 0.77 | 0.88 | 0.90 |

## Next-7-day realized volatility

| Model | QLIKE | vs HAR | DM p | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 |
|---|---|---|---|---|---|---|---|---|---|
| har | 0.1981 | **1.000×** | – | 1.00 | 1.00 | 1.00 | 1.00 | 1.00 | 1.00 |
| har_ext | 0.1964 | **0.992×** | 0.282 | 1.00 | 1.00 | 0.99 | 0.99 | 0.99 | 0.97 |
| ridge | 0.2028 | **1.024×** | 0.593 | 1.38 | 1.00 | 0.76 | 0.97 | 0.98 | 1.20 |
| xgboost | 0.2136 | **1.078×** | 0.150 | 1.37 | 1.17 | 0.77 | 1.21 | 1.08 | 1.01 |
| gru | 0.2252 | **1.137×** | 0.015 | 1.45 | 1.22 | 0.82 | 1.15 | 1.11 | 1.18 |

## Volatility-targeted Bitcoin holding

Each day the position is set to 50% ÷ forecast annualized volatility, capped at 100% (no leverage), with 0.10% cost per unit traded.

| Forecast used | Annual return | Volatility | Sharpe | Max drawdown | Average position | Meets A3 |
|---|---|---|---|---|---|---|
| buy_and_hold | +9.3% | +57% | 0.44 | -77% | 100% | – |
| trailing_30d_vol | +6.3% | +47% | 0.36 | -74% | 88% | no |
| har | +3.5% | +44% | 0.30 | -70% | 86% | no |
| har_ext | +3.4% | +44% | 0.30 | -70% | 86% | no |
| ridge | +4.5% | +44% | 0.32 | -70% | 87% | no |
| xgboost | +2.7% | +44% | 0.28 | -72% | 87% | no |
| gru | +5.0% | +44% | 0.33 | -68% | 87% | no |

## Scorecard

| ID | Outcome | Result | Pass |
|---|---|---|---|
| A1 | Next-day realized volatility | best challenger xgboost: QLIKE 0.869× HAR, DM p 0.000; passing: ridge, xgboost, gru | PASS |
| A2 | Next-7-day realized volatility | best challenger har_ext: QLIKE 0.992× HAR, DM p 0.282 | fail |
| A3 | Volatility-targeted Bitcoin (HAR forecast, primary) | Sharpe 0.30 vs 0.44 buy-and-hold; max drawdown -70% vs -77% | fail |
