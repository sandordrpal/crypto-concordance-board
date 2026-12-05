# Track B: ranking coins against each other

68 coins with hourly Binance data · 52 eligible coins in a typical week (min 33, max 64) · weekly rebalancing from 2021-01-01 · models refit every 13 weeks · 0.10% cost per side · runtime 1.1 min

IC is the rank correlation between a model's scores and the next week's returns across coins (0 = no information). The top-fifth portfolio holds the highest-scored coins in equal weights; equal weight (EW) holds every eligible coin.

| Model | Mean IC | IC t-stat | Weeks IC > 0 | Top-fifth Sharpe | EW Sharpe | Excess t-stat | Top-fifth annual | EW annual | Long-short Sharpe | Turnover/week |
|---|---|---|---|---|---|---|---|---|---|---|
| momentum_4w | -0.027 | -2.19 | 48% | 0.65 | 0.63 | 0.23 | +21% | +19% | 0.20 | 72% |
| ridge | +0.076 | 4.94 | 61% | 0.59 | 0.63 | -0.87 | +18% | +19% | -0.45 | 50% |
| xgboost | +0.086 | 7.04 | 65% | 0.68 | 0.63 | -0.06 | +27% | +19% | -0.17 | 88% |
| mlp | +0.079 | 7.20 | 64% | 0.60 | 0.63 | -0.56 | +18% | +19% | 0.15 | 97% |

Mean IC by year:

| Model | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 |
|---|---|---|---|---|---|---|
| momentum_4w | -0.068 | +0.010 | -0.010 | -0.036 | +0.010 | -0.070 |
| ridge | -0.020 | +0.128 | +0.042 | +0.070 | +0.119 | +0.124 |
| xgboost | +0.024 | +0.119 | +0.078 | +0.089 | +0.105 | +0.100 |
| mlp | +0.013 | +0.126 | +0.062 | +0.072 | +0.094 | +0.112 |

Caveat stated in advance: the coin list is today's large coins, so past altcoin returns are flattered (survivorship bias).

## Scorecard

| ID | Outcome | Result | Pass |
|---|---|---|---|
| B1 | Weekly rank IC of coin forecasts | best mlp: mean IC +0.079, t 7.20; momentum_4w -0.027, ridge +0.076, xgboost +0.086, mlp +0.079 | PASS |
| B2 | Top-fifth long-only vs equal weight, after costs | best momentum_4w: Sharpe 0.65 vs 0.63 EW, excess t 0.23 | fail |
