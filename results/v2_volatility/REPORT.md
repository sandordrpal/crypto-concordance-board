# Track A, version 2: Bitcoin volatility

Pre-registered in OUTCOMES.md (Version 2). Out of sample 2023-01-01 to 2026-12-17 (1447 days), the same for every cell. Ridge = simple family, XGBoost = complex family; F0 = version 1 inputs, F1 = F0 + a few, F2 = F0 + all free inputs.

- F1 adds 4: harq, x_dvol, xvol_eth, xvol_alt
- F2 adds 20 more: fut_funding_d, fut_premium_d, fut_flow_d, fut_spot_volume, oi_chg_1d, oi_chg_7d, top_ls_pos, ls_acct, taker_ls_d, cb_premium_d, x_dvol_eth, vrp, fomc_next_day, fomc_next_7d, cpi_next_day, etf_flow_1d, etf_flow_5d, large_share_d, large_imb_d, xl_imb_d

## Next-day volatility (primary, A1)

QLIKE relative to HAR; below 1.00 is better. Pass = lower than HAR with DM p < 0.05.

| Cell | Inputs | QLIKE vs HAR | DM p | A1 | Next-7-day vs HAR (A2) | Vol-target Sharpe (A3) | Max drawdown |
|---|---|---|---|---|---|---|---|
| F0-ridge | 20 | **0.872×** | 0.000 | PASS | 1.014× (fail) | 0.76 (fail) | -60% |
| F0-xgboost | 20 | **0.843×** | 0.000 | PASS | 1.013× (fail) | 0.73 (fail) | -60% |
| F1-ridge | 24 | **0.874×** | 0.000 | PASS | 0.975× (fail) | 0.76 (fail) | -59% |
| F1-xgboost | 24 | **0.837×** | 0.000 | PASS | 0.964× (fail) | 0.73 (fail) | -59% |
| F2-ridge | 44 | **0.897×** | 0.000 | PASS | 0.988× (fail) | 0.74 (fail) | -60% |
| F2-xgboost | 44 | **0.844×** | 0.000 | PASS | 0.981× (fail) | 0.76 (fail) | -58% |

Buy and hold over the window: Sharpe 0.78, max drawdown -65%; HAR vol-target Sharpe 0.68.

## Pre-registered comparisons

Diebold-Mariano on the primary loss, Holm-corrected over the nine tests. A positive statistic favours the challenger.

| Comparison | DM statistic | p | Holm p | Result |
|---|---|---|---|---|
| F1 vs F0 (ridge) | -0.17 | 0.8614 | 1.0000 | no significant difference |
| F2 vs F0 (ridge) | -1.94 | 0.0519 | 0.3632 | no significant difference |
| F2 vs F1 (ridge) | -2.13 | 0.0330 | 0.2640 | no significant difference |
| F1 vs F0 (xgboost) | 0.36 | 0.7196 | 1.0000 | no significant difference |
| F2 vs F0 (xgboost) | -0.07 | 0.9417 | 1.0000 | no significant difference |
| F2 vs F1 (xgboost) | -0.49 | 0.6265 | 1.0000 | no significant difference |
| xgboost vs ridge (F0) | 1.34 | 0.1788 | 0.8940 | no significant difference |
| xgboost vs ridge (F1) | 1.57 | 0.1164 | 0.6985 | no significant difference |
| xgboost vs ridge (F2) | 2.23 | 0.0254 | 0.2290 | no significant difference |

## Decision

Best cell on the primary metric: **F1-xgboost**. Live-test candidate: **F0-ridge** (simplest cell that passes the primary outcome and is not significantly worse than the best).

Information only, not investment advice.
