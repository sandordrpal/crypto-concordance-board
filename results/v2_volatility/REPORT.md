# Track A, version 2: Bitcoin volatility

Pre-registered in OUTCOMES.md (Version 2). Out of sample 2023-01-01 to 2026-12-24 (1454 days), the same for every cell. Ridge = simple family, XGBoost = complex family; F0 = version 1 inputs, F1 = F0 + a few, F2 = F0 + all free inputs.

- F1 adds 4: harq, x_dvol, xvol_eth, xvol_alt
- F2 adds 20 more: fut_funding_d, fut_premium_d, fut_flow_d, fut_spot_volume, oi_chg_1d, oi_chg_7d, top_ls_pos, ls_acct, taker_ls_d, cb_premium_d, x_dvol_eth, vrp, fomc_next_day, fomc_next_7d, cpi_next_day, etf_flow_1d, etf_flow_5d, large_share_d, large_imb_d, xl_imb_d

## Next-day volatility (primary, A1)

QLIKE relative to HAR; below 1.00 is better. Pass = lower than HAR with DM p < 0.05.

| Cell | Inputs | QLIKE vs HAR | DM p | A1 | Next-7-day vs HAR (A2) | Vol-target Sharpe (A3) | Max drawdown |
|---|---|---|---|---|---|---|---|
| F0-ridge | 23 | **0.882×** | 0.000 | PASS | 0.972× (fail) | 0.79 (fail) | -60% |
| F0-xgboost | 23 | **0.832×** | 0.000 | PASS | 0.996× (fail) | 0.73 (fail) | -60% |
| F1-ridge | 27 | **0.881×** | 0.000 | PASS | 0.990× (fail) | 0.80 (fail) | -59% |
| F1-xgboost | 27 | **0.834×** | 0.000 | PASS | 0.991× (fail) | 0.74 (fail) | -59% |
| F2-ridge | 47 | **0.898×** | 0.000 | PASS | 1.011× (fail) | 0.77 (fail) | -60% |
| F2-xgboost | 47 | **0.830×** | 0.000 | PASS | 1.001× (fail) | 0.79 (fail) | -58% |

Buy and hold over the window: Sharpe 0.82, max drawdown -65%; HAR vol-target Sharpe 0.72.

## Pre-registered comparisons

Diebold-Mariano on the primary loss, Holm-corrected over the nine tests. A positive statistic favours the challenger.

| Comparison | DM statistic | p | Holm p | Result |
|---|---|---|---|---|
| F1 vs F0 (ridge) | 0.15 | 0.8775 | 1.0000 | no significant difference |
| F2 vs F0 (ridge) | -1.14 | 0.2524 | 1.0000 | no significant difference |
| F2 vs F1 (ridge) | -1.68 | 0.0935 | 0.5811 | no significant difference |
| F1 vs F0 (xgboost) | -0.16 | 0.8706 | 1.0000 | no significant difference |
| F2 vs F0 (xgboost) | 0.10 | 0.9183 | 1.0000 | no significant difference |
| F2 vs F1 (xgboost) | 0.35 | 0.7280 | 1.0000 | no significant difference |
| xgboost vs ridge (F0) | 1.73 | 0.0830 | 0.5811 | no significant difference |
| xgboost vs ridge (F1) | 2.07 | 0.0389 | 0.3109 | no significant difference |
| xgboost vs ridge (F2) | 2.55 | 0.0109 | 0.0979 | no significant difference |

## Decision

Best cell on the primary metric: **F2-xgboost**. Live-test candidate: **F0-ridge** (simplest cell that passes the primary outcome and is not significantly worse than the best).

Information only, not investment advice.
