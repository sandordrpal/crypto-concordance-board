# Track A, version 2: Bitcoin volatility

Pre-registered in OUTCOMES.md (Version 2). Out of sample 2023-01-01 to 2026-12-03 (1433 days), the same for every cell. Ridge = simple family, XGBoost = complex family; F0 = version 1 inputs, F1 = F0 + a few, F2 = F0 + all free inputs.

- F1 adds 4: harq, x_dvol, xvol_eth, xvol_alt
- F2 adds 20 more: fut_funding_d, fut_premium_d, fut_flow_d, fut_spot_volume, oi_chg_1d, oi_chg_7d, top_ls_pos, ls_acct, taker_ls_d, cb_premium_d, x_dvol_eth, vrp, fomc_next_day, fomc_next_7d, cpi_next_day, etf_flow_1d, etf_flow_5d, large_share_d, large_imb_d, xl_imb_d

## Next-day volatility (primary, A1)

QLIKE relative to HAR; below 1.00 is better. Pass = lower than HAR with DM p < 0.05.

| Cell | Inputs | QLIKE vs HAR | DM p | A1 | Next-7-day vs HAR (A2) | Vol-target Sharpe (A3) | Max drawdown |
|---|---|---|---|---|---|---|---|
| F0-ridge | 23 | **0.881×** | 0.000 | PASS | 0.933× (fail) | 0.76 (fail) | -59% |
| F0-xgboost | 23 | **0.832×** | 0.000 | PASS | 0.978× (fail) | 0.69 (fail) | -59% |
| F1-ridge | 27 | **0.879×** | 0.000 | PASS | 0.948× (fail) | 0.77 (fail) | -58% |
| F1-xgboost | 27 | **0.833×** | 0.000 | PASS | 0.965× (fail) | 0.71 (fail) | -58% |
| F2-ridge | 47 | **0.899×** | 0.000 | PASS | 0.979× (fail) | 0.74 (fail) | -59% |
| F2-xgboost | 47 | **0.831×** | 0.000 | PASS | 0.977× (fail) | 0.76 (fail) | -56% |

Buy and hold over the window: Sharpe 0.78, max drawdown -64%; HAR vol-target Sharpe 0.69.

## Pre-registered comparisons

Diebold-Mariano on the primary loss, Holm-corrected over the nine tests. A positive statistic favours the challenger.

| Comparison | DM statistic | p | Holm p | Result |
|---|---|---|---|---|
| F1 vs F0 (ridge) | 0.16 | 0.8693 | 1.0000 | no significant difference |
| F2 vs F0 (ridge) | -1.29 | 0.1963 | 0.9817 | no significant difference |
| F2 vs F1 (ridge) | -1.89 | 0.0587 | 0.4112 | no significant difference |
| F1 vs F0 (xgboost) | -0.08 | 0.9349 | 1.0000 | no significant difference |
| F2 vs F0 (xgboost) | 0.01 | 0.9935 | 1.0000 | no significant difference |
| F2 vs F1 (xgboost) | 0.10 | 0.9197 | 1.0000 | no significant difference |
| xgboost vs ridge (F0) | 1.69 | 0.0917 | 0.5504 | no significant difference |
| xgboost vs ridge (F1) | 2.08 | 0.0375 | 0.3003 | no significant difference |
| xgboost vs ridge (F2) | 2.64 | 0.0082 | 0.0742 | no significant difference |

## Decision

Best cell on the primary metric: **F2-xgboost**. Live-test candidate: **F0-ridge** (simplest cell that passes the primary outcome and is not significantly worse than the best).

Information only, not investment advice.
