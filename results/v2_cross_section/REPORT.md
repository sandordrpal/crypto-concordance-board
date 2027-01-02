# Track B, version 2: ranking coins

Pre-registered in OUTCOMES.md (Version 2). Out of sample 2023-01-01 to 2026-12-20 (208 weekly formations), the same for every cell. Ridge = simple family, XGBoost = complex family; F0 = version 1 inputs, F1 = F0 + a few, F2 = F0 + all free inputs.

- F1 adds 11: ma_gap_3, ma_gap_5, ma_gap_10, ma_gap_100, vol_ma_3, vol_ma_5, vol_ma_10, vol_ma_20, vol_ma_100, macd, carry_4w
- F2 adds 8 more: funding_change, premium_4w, fut_flow_4w, fut_share_4w, oi_change_4w, top_ls_pos, ls_acct, taker_ls

## Weekly rank IC (primary, B1) and the top-fifth portfolio (B2)

B1 passes when mean IC > 0 with Newey-West t > 2. B2 needs a top-fifth Sharpe above equal weight and excess return t > 2.

| Cell | Inputs | Mean IC | IC t | B1 | Top-fifth Sharpe | EW Sharpe | Excess t | B2 | Turnover/week |
|---|---|---|---|---|---|---|---|---|---|
| F0-ridge | 22 | **+0.087** | 4.39 | PASS | 0.32 | 0.36 | -0.66 | fail | 45% |
| F0-xgboost | 22 | **+0.091** | 6.32 | PASS | 0.23 | 0.36 | -1.04 | fail | 82% |
| F1-ridge | 33 | **+0.083** | 4.21 | PASS | 0.28 | 0.36 | -0.81 | fail | 62% |
| F1-xgboost | 33 | **+0.082** | 5.48 | PASS | 0.16 | 0.36 | -1.41 | fail | 83% |
| F2-ridge | 41 | **+0.091** | 4.69 | PASS | 0.22 | 0.36 | -1.02 | fail | 60% |
| F2-xgboost | 41 | **+0.086** | 5.88 | PASS | 0.31 | 0.36 | -0.62 | fail | 84% |

Reference, 4-week momentum rule: mean IC -0.026 (t -1.83).

## Pre-registered comparisons

Diebold-Mariano on the primary loss, Holm-corrected over the nine tests. A positive statistic favours the challenger.

| Comparison | DM statistic | p | Holm p | Result |
|---|---|---|---|---|
| F1 vs F0 (ridge) | -1.03 | 0.3030 | 1.0000 | no significant difference |
| F2 vs F0 (ridge) | 0.76 | 0.4465 | 1.0000 | no significant difference |
| F2 vs F1 (ridge) | 1.62 | 0.1052 | 0.8416 | no significant difference |
| F1 vs F0 (xgboost) | -1.70 | 0.0896 | 0.8062 | no significant difference |
| F2 vs F0 (xgboost) | -0.86 | 0.3884 | 1.0000 | no significant difference |
| F2 vs F1 (xgboost) | 0.82 | 0.4130 | 1.0000 | no significant difference |
| xgboost vs ridge (F0) | 0.37 | 0.7134 | 1.0000 | no significant difference |
| xgboost vs ridge (F1) | -0.10 | 0.9165 | 1.0000 | no significant difference |
| xgboost vs ridge (F2) | -0.52 | 0.6055 | 1.0000 | no significant difference |

## Decision

Best cell on the primary metric: **F2-ridge**. Live-test candidate: **F0-ridge** (simplest cell that passes the primary outcome and is not significantly worse than the best).

Information only, not investment advice.
