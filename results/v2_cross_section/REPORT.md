# Track B, version 2: ranking coins

Pre-registered in OUTCOMES.md (Version 2). Out of sample 2023-01-01 to 2026-12-06 (206 weekly formations), the same for every cell. Ridge = simple family, XGBoost = complex family; F0 = version 1 inputs, F1 = F0 + a few, F2 = F0 + all free inputs.

- F1 adds 11: ma_gap_3, ma_gap_5, ma_gap_10, ma_gap_100, vol_ma_3, vol_ma_5, vol_ma_10, vol_ma_20, vol_ma_100, macd, carry_4w
- F2 adds 8 more: funding_change, premium_4w, fut_flow_4w, fut_share_4w, oi_change_4w, top_ls_pos, ls_acct, taker_ls

## Weekly rank IC (primary, B1) and the top-fifth portfolio (B2)

B1 passes when mean IC > 0 with Newey-West t > 2. B2 needs a top-fifth Sharpe above equal weight and excess return t > 2.

| Cell | Inputs | Mean IC | IC t | B1 | Top-fifth Sharpe | EW Sharpe | Excess t | B2 | Turnover/week |
|---|---|---|---|---|---|---|---|---|---|
| F0-ridge | 22 | **+0.088** | 4.40 | PASS | 0.32 | 0.36 | -0.65 | fail | 46% |
| F0-xgboost | 22 | **+0.095** | 6.40 | PASS | 0.33 | 0.36 | -0.56 | fail | 84% |
| F1-ridge | 33 | **+0.084** | 4.23 | PASS | 0.28 | 0.36 | -0.80 | fail | 62% |
| F1-xgboost | 33 | **+0.088** | 6.12 | PASS | 0.34 | 0.36 | -0.50 | fail | 87% |
| F2-ridge | 41 | **+0.093** | 4.70 | PASS | 0.23 | 0.36 | -0.98 | fail | 60% |
| F2-xgboost | 41 | **+0.089** | 5.71 | PASS | 0.28 | 0.36 | -0.81 | fail | 86% |

Reference, 4-week momentum rule: mean IC -0.027 (t -1.91).

## Pre-registered comparisons

Diebold-Mariano on the primary loss, Holm-corrected over the nine tests. A positive statistic favours the challenger.

| Comparison | DM statistic | p | Holm p | Result |
|---|---|---|---|---|
| F1 vs F0 (ridge) | -0.97 | 0.3301 | 1.0000 | no significant difference |
| F2 vs F0 (ridge) | 0.83 | 0.4039 | 1.0000 | no significant difference |
| F2 vs F1 (ridge) | 1.65 | 0.0997 | 0.8975 | no significant difference |
| F1 vs F0 (xgboost) | -1.38 | 0.1689 | 1.0000 | no significant difference |
| F2 vs F0 (xgboost) | -1.04 | 0.2997 | 1.0000 | no significant difference |
| F2 vs F1 (xgboost) | 0.12 | 0.9067 | 1.0000 | no significant difference |
| xgboost vs ridge (F0) | 0.65 | 0.5165 | 1.0000 | no significant difference |
| xgboost vs ridge (F1) | 0.37 | 0.7091 | 1.0000 | no significant difference |
| xgboost vs ridge (F2) | -0.43 | 0.6685 | 1.0000 | no significant difference |

## Decision

Best cell on the primary metric: **F0-xgboost**. Live-test candidate: **F0-ridge** (simplest cell that passes the primary outcome and is not significantly worse than the best).

Information only, not investment advice.
