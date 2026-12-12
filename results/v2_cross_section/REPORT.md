# Track B, version 2: ranking coins

Pre-registered in OUTCOMES.md (Version 2). Out of sample 2023-01-01 to 2026-11-29 (205 weekly formations), the same for every cell. Ridge = simple family, XGBoost = complex family; F0 = version 1 inputs, F1 = F0 + a few, F2 = F0 + all free inputs.

- F1 adds 11: ma_gap_3, ma_gap_5, ma_gap_10, ma_gap_100, vol_ma_3, vol_ma_5, vol_ma_10, vol_ma_20, vol_ma_100, macd, carry_4w
- F2 adds 8 more: funding_change, premium_4w, fut_flow_4w, fut_share_4w, oi_change_4w, top_ls_pos, ls_acct, taker_ls

## Weekly rank IC (primary, B1) and the top-fifth portfolio (B2)

B1 passes when mean IC > 0 with Newey-West t > 2. B2 needs a top-fifth Sharpe above equal weight and excess return t > 2.

| Cell | Inputs | Mean IC | IC t | B1 | Top-fifth Sharpe | EW Sharpe | Excess t | B2 | Turnover/week |
|---|---|---|---|---|---|---|---|---|---|
| F0-ridge | 22 | **+0.087** | 4.32 | PASS | 0.32 | 0.37 | -0.72 | fail | 45% |
| F0-xgboost | 22 | **+0.089** | 6.08 | PASS | 0.19 | 0.37 | -1.29 | fail | 81% |
| F1-ridge | 33 | **+0.082** | 4.15 | PASS | 0.28 | 0.37 | -0.87 | fail | 61% |
| F1-xgboost | 33 | **+0.084** | 5.69 | PASS | 0.24 | 0.37 | -1.03 | fail | 85% |
| F2-ridge | 41 | **+0.091** | 4.64 | PASS | 0.22 | 0.37 | -1.05 | fail | 60% |
| F2-xgboost | 41 | **+0.088** | 5.78 | PASS | 0.25 | 0.37 | -0.97 | fail | 83% |

Reference, 4-week momentum rule: mean IC -0.027 (t -1.89).

## Pre-registered comparisons

Diebold-Mariano on the primary loss, Holm-corrected over the nine tests. A positive statistic favours the challenger.

| Comparison | DM statistic | p | Holm p | Result |
|---|---|---|---|---|
| F1 vs F0 (ridge) | -0.99 | 0.3203 | 1.0000 | no significant difference |
| F2 vs F0 (ridge) | 0.80 | 0.4250 | 1.0000 | no significant difference |
| F2 vs F1 (ridge) | 1.62 | 0.1047 | 0.9421 | no significant difference |
| F1 vs F0 (xgboost) | -0.85 | 0.3927 | 1.0000 | no significant difference |
| F2 vs F0 (xgboost) | -0.09 | 0.9266 | 1.0000 | no significant difference |
| F2 vs F1 (xgboost) | 0.76 | 0.4493 | 1.0000 | no significant difference |
| xgboost vs ridge (F0) | 0.22 | 0.8240 | 1.0000 | no significant difference |
| xgboost vs ridge (F1) | 0.17 | 0.8622 | 1.0000 | no significant difference |
| xgboost vs ridge (F2) | -0.29 | 0.7681 | 1.0000 | no significant difference |

## Decision

Best cell on the primary metric: **F2-ridge**. Live-test candidate: **F0-ridge** (simplest cell that passes the primary outcome and is not significantly worse than the best).

Information only, not investment advice.
