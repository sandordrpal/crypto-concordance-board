# Track A, version 2: Bitcoin volatility

Pre-registered in OUTCOMES.md (Version 2). Out of sample 2023-01-01 to 2026-12-10 (1440 days), the same for every cell. Ridge = simple family, XGBoost = complex family; F0 = version 1 inputs, F1 = F0 + a few, F2 = F0 + all free inputs.

- F1 adds 4: harq, x_dvol, xvol_eth, xvol_alt
- F2 adds 20 more: fut_funding_d, fut_premium_d, fut_flow_d, fut_spot_volume, oi_chg_1d, oi_chg_7d, top_ls_pos, ls_acct, taker_ls_d, cb_premium_d, x_dvol_eth, vrp, fomc_next_day, fomc_next_7d, cpi_next_day, etf_flow_1d, etf_flow_5d, large_share_d, large_imb_d, xl_imb_d

## Next-day volatility (primary, A1)

QLIKE relative to HAR; below 1.00 is better. Pass = lower than HAR with DM p < 0.05.

| Cell | Inputs | QLIKE vs HAR | DM p | A1 | Next-7-day vs HAR (A2) | Vol-target Sharpe (A3) | Max drawdown |
|---|---|---|---|---|---|---|---|
| F0-ridge | 20 | **0.875×** | 0.000 | PASS | 0.938× (fail) | 0.77 (fail) | -61% |
| F0-xgboost | 20 | **0.835×** | 0.000 | PASS | 0.998× (fail) | 0.74 (fail) | -59% |
| F1-ridge | 24 | **0.871×** | 0.000 | PASS | 0.951× (fail) | 0.78 (fail) | -59% |
| F1-xgboost | 24 | **0.828×** | 0.000 | PASS | 1.008× (fail) | 0.72 (fail) | -59% |
| F2-ridge | 44 | **0.907×** | 0.004 | PASS | 0.981× (fail) | 0.76 (fail) | -59% |
| F2-xgboost | 44 | **0.841×** | 0.000 | PASS | 0.982× (fail) | 0.74 (fail) | -59% |

Buy and hold over the window: Sharpe 0.79, max drawdown -65%; HAR vol-target Sharpe 0.69.

## Pre-registered comparisons

Diebold-Mariano on the primary loss, Holm-corrected over the nine tests. A positive statistic favours the challenger.

| Comparison | DM statistic | p | Holm p | Result |
|---|---|---|---|---|
| F1 vs F0 (ridge) | 0.34 | 0.7347 | 1.0000 | no significant difference |
| F2 vs F0 (ridge) | -2.01 | 0.0441 | 0.3087 | no significant difference |
| F2 vs F1 (ridge) | -3.58 | 0.0003 | 0.0031 | F1-ridge better |
| F1 vs F0 (xgboost) | 0.59 | 0.5541 | 1.0000 | no significant difference |
| F2 vs F0 (xgboost) | -0.50 | 0.6169 | 1.0000 | no significant difference |
| F2 vs F1 (xgboost) | -1.09 | 0.2740 | 1.0000 | no significant difference |
| xgboost vs ridge (F0) | 1.66 | 0.0962 | 0.4808 | no significant difference |
| xgboost vs ridge (F1) | 1.79 | 0.0730 | 0.4380 | no significant difference |
| xgboost vs ridge (F2) | 2.59 | 0.0096 | 0.0765 | no significant difference |

## Decision

Best cell on the primary metric: **F1-xgboost**. Live-test candidate: **F0-ridge** (simplest cell that passes the primary outcome and is not significantly worse than the best).

Information only, not investment advice.
