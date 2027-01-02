# Track C, version 2: Bitcoin intraday

Pre-registered in OUTCOMES.md (Version 2). Out of sample 2023-01-01 to 2027-01-01 (35084 hours), the same for every cell. Ridge = simple family, XGBoost = complex family; F0 = version 1 inputs, F1 = F0 + a few, F2 = F0 + all free inputs.

- F1 adds 5: premium_1h, premium_chg_4h, funding_last, cb_premium, cb_premium_chg_4h
- F2 adds 23 more: oi_chg_1h, oi_chg_4h, oi_chg_24h, top_ls_pos, ls_acct, taker_ls, fut_flow_1h, fut_flow_4h, fut_spot_24h, dvol_level, dvol_chg_1h, dvol_chg_24h, eth_premium_1h, trade_size_z, fomc_soon, fomc_after, cpi_soon, cpi_after, etf_flow_1d, large_imb_1h, large_imb_4h, large_share_4h, xl_imb_4h

## Next-4-hour return (primary, C1) and the long/flat strategy (C2)

C1 passes when R²oos > 0 with DM p < 0.05 and hit rate > 51%. C2 needs a net Sharpe above buy-and-hold and positive net return in at least 3 of the 4 years.

| Cell | Inputs | R²oos | DM p | Hit rate | C1 | Strategy Sharpe | Positive years | Time invested | C2 |
|---|---|---|---|---|---|---|---|---|---|
| F0-ridge | 35 | **+0.005%** | 0.829 | 50.6% | fail | – | 0/5 | 0% | fail |
| F0-xgboost | 35 | **-0.146%** | 0.235 | 49.6% | fail | 0.08 | 1/5 | 1% | fail |
| F1-ridge | 40 | **+0.008%** | 0.832 | 50.2% | fail | – | 0/5 | 0% | fail |
| F1-xgboost | 40 | **-0.152%** | 0.321 | 49.9% | fail | 0.69 | 2/5 | 1% | fail |
| F2-ridge | 63 | **+0.161%** | 0.010 | 51.0% | fail | 0.49 | 1/5 | 0% | fail |
| F2-xgboost | 63 | **-0.002%** | 0.988 | 50.2% | fail | 0.94 | 2/5 | 1% | fail |

Buy and hold over the window: Sharpe 0.81, max drawdown -67%.

## Pre-registered comparisons

Diebold-Mariano on the primary loss, Holm-corrected over the nine tests. A positive statistic favours the challenger.

| Comparison | DM statistic | p | Holm p | Result |
|---|---|---|---|---|
| F1 vs F0 (ridge) | 0.16 | 0.8706 | 1.0000 | no significant difference |
| F2 vs F0 (ridge) | 2.72 | 0.0065 | 0.0519 | no significant difference |
| F2 vs F1 (ridge) | 2.79 | 0.0052 | 0.0470 | F2-ridge better |
| F1 vs F0 (xgboost) | -0.07 | 0.9428 | 1.0000 | no significant difference |
| F2 vs F0 (xgboost) | 2.32 | 0.0205 | 0.1438 | no significant difference |
| F2 vs F1 (xgboost) | 1.91 | 0.0560 | 0.3357 | no significant difference |
| xgboost vs ridge (F0) | -1.25 | 0.2096 | 0.8383 | no significant difference |
| xgboost vs ridge (F1) | -1.07 | 0.2860 | 0.8580 | no significant difference |
| xgboost vs ridge (F2) | -1.52 | 0.1288 | 0.6441 | no significant difference |

## Decision

Best cell on the primary metric: **F2-ridge**. Live-test candidate: **none** (no cell passes the primary outcome).

Information only, not investment advice.
