# Track B: ranking coins against each other

68 coins with hourly Binance data · 52 eligible coins in a typical week (min 33, max 64) · weekly rebalancing from 2021-01-01 · models refit every 13 weeks · 0.10% cost per side · runtime 0.7 min

IC is the rank correlation between a model's scores and the next week's returns across coins (0 = no information). The top-fifth portfolio holds the highest-scored coins in equal weights; equal weight (EW) holds every eligible coin.

| Model | Mean IC | IC t-stat | Weeks IC > 0 | Top-fifth Sharpe | EW Sharpe | Excess t-stat | Top-fifth annual | EW annual | Long-short Sharpe | Turnover/week |
|---|---|---|---|---|---|---|---|---|---|---|
| momentum_4w | -0.027 | -2.23 | 48% | 0.62 | 0.60 | 0.23 | +18% | +16% | 0.20 | 72% |
| ridge | +0.076 | 5.00 | 61% | 0.55 | 0.60 | -0.88 | +15% | +16% | -0.43 | 50% |
| xgboost | +0.083 | 7.00 | 61% | 0.58 | 0.60 | -0.48 | +17% | +16% | -0.32 | 89% |
| mlp | +0.079 | 7.29 | 65% | 0.64 | 0.60 | 0.05 | +22% | +16% | 0.05 | 98% |

Mean IC by year:

| Model | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 |
|---|---|---|---|---|---|---|
| momentum_4w | -0.068 | +0.010 | -0.010 | -0.036 | +0.010 | -0.067 |
| ridge | -0.020 | +0.128 | +0.042 | +0.070 | +0.119 | +0.120 |
| xgboost | +0.020 | +0.115 | +0.081 | +0.085 | +0.101 | +0.097 |
| mlp | +0.025 | +0.121 | +0.063 | +0.074 | +0.093 | +0.102 |

Caveat stated in advance: the coin list is today's large coins, so past altcoin returns are flattered (survivorship bias).

## Scorecard

| ID | Outcome | Result | Pass |
|---|---|---|---|
| B1 | Weekly rank IC of coin forecasts | best mlp: mean IC +0.079, t 7.29; momentum_4w -0.027, ridge +0.076, xgboost +0.083, mlp +0.079 | PASS |
| B2 | Top-fifth long-only vs equal weight, after costs | best momentum_4w: Sharpe 0.62 vs 0.60 EW, excess t 0.23 | fail |
