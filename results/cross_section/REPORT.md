# Track B: ranking coins against each other

68 coins with hourly Binance data · 52 eligible coins in a typical week (min 33, max 64) · weekly rebalancing from 2021-01-01 · models refit every 13 weeks · 0.10% cost per side · runtime 0.6 min

IC is the rank correlation between a model's scores and the next week's returns across coins (0 = no information). The top-fifth portfolio holds the highest-scored coins in equal weights; equal weight (EW) holds every eligible coin.

| Model | Mean IC | IC t-stat | Weeks IC > 0 | Top-fifth Sharpe | EW Sharpe | Excess t-stat | Top-fifth annual | EW annual | Long-short Sharpe | Turnover/week |
|---|---|---|---|---|---|---|---|---|---|---|
| momentum_4w | -0.028 | -2.27 | 48% | 0.63 | 0.61 | 0.25 | +19% | +17% | 0.20 | 72% |
| ridge | +0.075 | 4.93 | 61% | 0.55 | 0.61 | -0.92 | +15% | +17% | -0.45 | 50% |
| xgboost | +0.080 | 6.70 | 64% | 0.56 | 0.61 | -0.69 | +15% | +17% | -0.39 | 89% |
| mlp | +0.076 | 6.63 | 64% | 0.61 | 0.61 | -0.20 | +19% | +17% | -0.22 | 98% |

Mean IC by year:

| Model | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 |
|---|---|---|---|---|---|---|
| momentum_4w | -0.068 | +0.010 | -0.010 | -0.036 | +0.010 | -0.075 |
| ridge | -0.020 | +0.128 | +0.042 | +0.070 | +0.119 | +0.120 |
| xgboost | +0.015 | +0.111 | +0.078 | +0.077 | +0.099 | +0.103 |
| mlp | +0.014 | +0.114 | +0.064 | +0.069 | +0.101 | +0.099 |

Caveat stated in advance: the coin list is today's large coins, so past altcoin returns are flattered (survivorship bias).

## Scorecard

| ID | Outcome | Result | Pass |
|---|---|---|---|
| B1 | Weekly rank IC of coin forecasts | best xgboost: mean IC +0.080, t 6.70; momentum_4w -0.028, ridge +0.075, xgboost +0.080, mlp +0.076 | PASS |
| B2 | Top-fifth long-only vs equal weight, after costs | best momentum_4w: Sharpe 0.63 vs 0.61 EW, excess t 0.25 | fail |
