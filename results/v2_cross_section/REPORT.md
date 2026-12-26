# Track B, version 2: ranking coins

Pre-registered in OUTCOMES.md (Version 2). Out of sample 2023-01-01 to 2026-12-13 (207 weekly formations), the same for every cell. Ridge = simple family, XGBoost = complex family; F0 = version 1 inputs, F1 = F0 + a few, F2 = F0 + all free inputs.

- F1 adds 11: ma_gap_3, ma_gap_5, ma_gap_10, ma_gap_100, vol_ma_3, vol_ma_5, vol_ma_10, vol_ma_20, vol_ma_100, macd, carry_4w
- F2 adds 8 more: funding_change, premium_4w, fut_flow_4w, fut_share_4w, oi_change_4w, top_ls_pos, ls_acct, taker_ls

## Weekly rank IC (primary, B1) and the top-fifth portfolio (B2)

B1 passes when mean IC > 0 with Newey-West t > 2. B2 needs a top-fifth Sharpe above equal weight and excess return t > 2.

| Cell | Inputs | Mean IC | IC t | B1 | Top-fifth Sharpe | EW Sharpe | Excess t | B2 | Turnover/week |
|---|---|---|---|---|---|---|---|---|---|
| F0-ridge | 22 | **+0.087** | 4.37 | PASS | 0.33 | 0.37 | -0.70 | fail | 45% |
| F0-xgboost | 22 | **+0.089** | 6.13 | PASS | 0.25 | 0.37 | -0.96 | fail | 86% |
| F1-ridge | 33 | **+0.083** | 4.19 | PASS | 0.28 | 0.37 | -0.84 | fail | 62% |
| F1-xgboost | 33 | **+0.087** | 6.30 | PASS | 0.30 | 0.37 | -0.71 | fail | 84% |
| F2-ridge | 41 | **+0.091** | 4.66 | PASS | 0.23 | 0.37 | -1.04 | fail | 60% |
| F2-xgboost | 41 | **+0.091** | 6.27 | PASS | 0.35 | 0.37 | -0.51 | fail | 85% |

Reference, 4-week momentum rule: mean IC -0.026 (t -1.87).

## Pre-registered comparisons

Diebold-Mariano on the primary loss, Holm-corrected over the nine tests. A positive statistic favours the challenger.

| Comparison | DM statistic | p | Holm p | Result |
|---|---|---|---|---|
| F1 vs F0 (ridge) | -1.00 | 0.3166 | 1.0000 | no significant difference |
| F2 vs F0 (ridge) | 0.74 | 0.4594 | 1.0000 | no significant difference |
| F2 vs F1 (ridge) | 1.57 | 0.1157 | 1.0000 | no significant difference |
| F1 vs F0 (xgboost) | -0.38 | 0.7003 | 1.0000 | no significant difference |
| F2 vs F0 (xgboost) | 0.24 | 0.8106 | 1.0000 | no significant difference |
| F2 vs F1 (xgboost) | 0.60 | 0.5482 | 1.0000 | no significant difference |
| xgboost vs ridge (F0) | 0.22 | 0.8228 | 1.0000 | no significant difference |
| xgboost vs ridge (F1) | 0.44 | 0.6618 | 1.0000 | no significant difference |
| xgboost vs ridge (F2) | 0.01 | 0.9938 | 1.0000 | no significant difference |

## Decision

Best cell on the primary metric: **F2-xgboost**. Live-test candidate: **F0-ridge** (simplest cell that passes the primary outcome and is not significantly worse than the best).

Information only, not investment advice.
