# Track A, version 2: Bitcoin volatility

Pre-registered in OUTCOMES.md (Version 2). Out of sample 2023-01-01 to 2026-12-31 (1461 days), the same for every cell. Ridge = simple family, XGBoost = complex family; F0 = version 1 inputs, F1 = F0 + a few, F2 = F0 + all free inputs.

- F1 adds 4: harq, x_dvol, xvol_eth, xvol_alt
- F2 adds 20 more: fut_funding_d, fut_premium_d, fut_flow_d, fut_spot_volume, oi_chg_1d, oi_chg_7d, top_ls_pos, ls_acct, taker_ls_d, cb_premium_d, x_dvol_eth, vrp, fomc_next_day, fomc_next_7d, cpi_next_day, etf_flow_1d, etf_flow_5d, large_share_d, large_imb_d, xl_imb_d

## Next-day volatility (primary, A1)

QLIKE relative to HAR; below 1.00 is better. Pass = lower than HAR with DM p < 0.05.

| Cell | Inputs | QLIKE vs HAR | DM p | A1 | Next-7-day vs HAR (A2) | Vol-target Sharpe (A3) | Max drawdown |
|---|---|---|---|---|---|---|---|
| F0-ridge | 21 | **0.883×** | 0.000 | PASS | 0.955× (fail) | 0.76 (fail) | -60% |
| F0-xgboost | 21 | **0.838×** | 0.000 | PASS | 1.016× (fail) | 0.74 (fail) | -59% |
| F1-ridge | 25 | **0.879×** | 0.000 | PASS | 0.956× (fail) | 0.78 (fail) | -59% |
| F1-xgboost | 25 | **0.825×** | 0.000 | PASS | 0.991× (fail) | 0.72 (fail) | -59% |
| F2-ridge | 45 | **0.906×** | 0.002 | PASS | 0.976× (fail) | 0.75 (fail) | -60% |
| F2-xgboost | 45 | **0.835×** | 0.000 | PASS | 0.972× (fail) | 0.73 (fail) | -59% |

Buy and hold over the window: Sharpe 0.79, max drawdown -65%; HAR vol-target Sharpe 0.69.

## Pre-registered comparisons

Diebold-Mariano on the primary loss, Holm-corrected over the nine tests. A positive statistic favours the challenger.

| Comparison | DM statistic | p | Holm p | Result |
|---|---|---|---|---|
| F1 vs F0 (ridge) | 0.29 | 0.7746 | 1.0000 | no significant difference |
| F2 vs F0 (ridge) | -1.50 | 0.1337 | 0.6683 | no significant difference |
| F2 vs F1 (ridge) | -2.60 | 0.0092 | 0.0738 | no significant difference |
| F1 vs F0 (xgboost) | 1.11 | 0.2684 | 1.0000 | no significant difference |
| F2 vs F0 (xgboost) | 0.18 | 0.8541 | 1.0000 | no significant difference |
| F2 vs F1 (xgboost) | -0.89 | 0.3734 | 1.0000 | no significant difference |
| xgboost vs ridge (F0) | 1.79 | 0.0740 | 0.4437 | no significant difference |
| xgboost vs ridge (F1) | 2.33 | 0.0199 | 0.1390 | no significant difference |
| xgboost vs ridge (F2) | 3.03 | 0.0025 | 0.0223 | F2-xgboost better |

## Decision

Best cell on the primary metric: **F1-xgboost**. Live-test candidate: **F0-ridge** (simplest cell that passes the primary outcome and is not significantly worse than the best).

Information only, not investment advice.
