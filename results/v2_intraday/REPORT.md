# Track C, version 2: Bitcoin intraday

Pre-registered in OUTCOMES.md (Version 2). Out of sample 2023-01-01 to 2026-12-11 (34580 hours), the same for every cell. Ridge = simple family, XGBoost = complex family; F0 = version 1 inputs, F1 = F0 + a few, F2 = F0 + all free inputs.

- F1 adds 5: premium_1h, premium_chg_4h, funding_last, cb_premium, cb_premium_chg_4h
- F2 adds 23 more: oi_chg_1h, oi_chg_4h, oi_chg_24h, top_ls_pos, ls_acct, taker_ls, fut_flow_1h, fut_flow_4h, fut_spot_24h, dvol_level, dvol_chg_1h, dvol_chg_24h, eth_premium_1h, trade_size_z, fomc_soon, fomc_after, cpi_soon, cpi_after, etf_flow_1d, large_imb_1h, large_imb_4h, large_share_4h, xl_imb_4h

## Next-4-hour return (primary, C1) and the long/flat strategy (C2)

C1 passes when R²oos > 0 with DM p < 0.05 and hit rate > 51%. C2 needs a net Sharpe above buy-and-hold and positive net return in at least 3 of the 4 years.

| Cell | Inputs | R²oos | DM p | Hit rate | C1 | Strategy Sharpe | Positive years | Time invested | C2 |
|---|---|---|---|---|---|---|---|---|---|
| F0-ridge | 35 | **+0.006%** | 0.806 | 50.6% | fail | – | 0/4 | 0% | fail |
| F0-xgboost | 35 | **-0.146%** | 0.247 | 49.7% | fail | 0.08 | 1/4 | 1% | fail |
| F1-ridge | 40 | **+0.009%** | 0.811 | 50.2% | fail | – | 0/4 | 0% | fail |
| F1-xgboost | 40 | **-0.055%** | 0.722 | 49.8% | fail | 1.10 | 2/4 | 1% | fail |
| F2-ridge | 63 | **+0.183%** | 0.004 | 51.0% | PASS | 0.49 | 1/4 | 0% | fail |
| F2-xgboost | 63 | **-0.051%** | 0.669 | 49.8% | fail | 0.83 | 2/4 | 1% | fail |

Buy and hold over the window: Sharpe 0.79, max drawdown -67%.

## Pre-registered comparisons

Diebold-Mariano on the primary loss, Holm-corrected over the nine tests. A positive statistic favours the challenger.

| Comparison | DM statistic | p | Holm p | Result |
|---|---|---|---|---|
| F1 vs F0 (ridge) | 0.18 | 0.8566 | 1.0000 | no significant difference |
| F2 vs F0 (ridge) | 3.09 | 0.0020 | 0.0160 | F2-ridge better |
| F2 vs F1 (ridge) | 3.18 | 0.0015 | 0.0131 | F2-ridge better |
| F1 vs F0 (xgboost) | 1.31 | 0.1902 | 1.0000 | no significant difference |
| F2 vs F0 (xgboost) | 1.38 | 0.1669 | 1.0000 | no significant difference |
| F2 vs F1 (xgboost) | 0.04 | 0.9670 | 1.0000 | no significant difference |
| xgboost vs ridge (F0) | -1.23 | 0.2187 | 1.0000 | no significant difference |
| xgboost vs ridge (F1) | -0.42 | 0.6758 | 1.0000 | no significant difference |
| xgboost vs ridge (F2) | -2.06 | 0.0396 | 0.2772 | no significant difference |

## Decision

Best cell on the primary metric: **F2-ridge**. Live-test candidate: **F2-ridge** (simplest cell that passes the primary outcome and is not significantly worse than the best).

Information only, not investment advice.
