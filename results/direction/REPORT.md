# Bitcoin model comparison: train, validate, test

Run: 2026-12-26 09:17 UTC · data collected 2026-12-26T08:53:48+00:00 · 47 of 48 series loaded · price base `btc` · runtime 16.2 min

**How to read this.** R²oos compares each model with the random-walk forecast (tomorrow's price = today's). 0 means no better than the random walk, negative means worse. The Diebold-Mariano p-value (DM p) tests whether a model beats the random walk by more than chance. A model should also beat the constant-drift forecast (the average past return, row `mean`). The overfit gap is in-sample R²oos minus test R²oos.

## Split

| Block | Period | Used for |
|---|---|---|
| Train | 2018-03-01 to 2022-12-31 | fitting |
| Validation | 2023-01-01 to 2023-12-31 | choosing hyperparameters and early stopping |
| Test | 2024-01-01 to latest | scored once, after refitting on train + validation |

![Test R² by model and target](test_r2_by_model.png)

![30-day return: running advantage over the random walk](r30_cumulative_advantage.png)

## Next 1 day return (`r1`, 1 d)

Rows: train 1766, validation 365, test 1089 (2024-01-01 to 2026-12-24) · 189 features

| Model | Train R²oos | Val R²oos | Test R²oos | Test direction hit | Test DM p | Overfit gap | Half-years beating RW |
|---|---|---|---|---|---|---|---|
| zero | +0.00% | +0.00% | **+0.00%** | – | – | +0.00% | 0/6 |
| mean | +0.00% | +0.23% | **-0.04%** | 0.500 | 0.788 | +0.07% | 3/6 |
| ridge | +0.49% | -0.25% | **+0.03%** | 0.504 | 0.891 | +0.46% | 3/6 |
| poly2 | +4.84% | +0.69% | **-0.36%** | 0.493 | 0.575 | +5.13% | 2/6 |
| xgboost | +1.99% | +0.37% | **+0.03%** | 0.489 | 0.900 | +1.96% | 4/6 |
| ridge_fixed | +17.57% | -76.87% | **-127.99%** | 0.534 | 0.000 | +143.15% | 0/6 |
| poly2_fixed | +19.67% | -80.55% | **-32.98%** | 0.487 | 0.000 | +50.84% | 0/6 |
| xgb_fixed | +46.63% | -18.00% | **-3.68%** | 0.504 | 0.083 | +45.73% | 1/6 |
| gru | +2.44% | -1.46% | **-2.64%** | 0.505 | 0.016 | +6.26% | 0/6 |
| gru_fixed | +33.54% | -65.90% | **-49.56%** | 0.521 | 0.000 | +84.99% | 0/6 |

Ranking on test with overfitting flags:

- **xgboost**: test R²oos +0.03%, DM p vs random walk 0.900, vs drift 0.615 · no risk flags
- **ridge**: test R²oos +0.03%, DM p vs random walk 0.891, vs drift 0.540 · no risk flags
- **poly2**: test R²oos -0.36%, DM p vs random walk 0.575, vs drift 0.604 · risk: large in-sample vs test gap, loses to random walk in most half-years, no better than the constant-drift forecast
- **gru**: test R²oos -2.64%, DM p vs random walk 0.016, vs drift 0.011 · risk: large in-sample vs test gap, loses to random walk in most half-years, no better than the constant-drift forecast

**Verdict:** no model beats both the random walk and the constant drift significantly without an overfitting flag.

Overfitting probes (fixed settings, no validation brake): ridge_fixed in-sample +15.2% → test -128.0%; poly2_fixed in-sample +17.9% → test -33.0%; xgb_fixed in-sample +42.1% → test -3.7%; gru_fixed in-sample +35.4% → test -49.6%

GRU test R²oos by seed: -3.54%, -2.59%, -2.59%, -3.35%, -3.08%

## Next 7 day return (`r7`, 7 d)

Rows: train 1760, validation 365, test 1083 (2024-01-01 to 2026-12-18) · 189 features

| Model | Train R²oos | Val R²oos | Test R²oos | Test direction hit | Test DM p | Overfit gap | Half-years beating RW |
|---|---|---|---|---|---|---|---|
| zero | +0.00% | +0.00% | **+0.00%** | – | – | +0.00% | 0/6 |
| mean | +0.03% | +1.24% | **-0.35%** | 0.502 | 0.701 | +0.57% | 3/6 |
| ridge | +2.39% | -1.03% | **-0.12%** | 0.504 | 0.917 | +2.49% | 3/6 |
| poly2 | +0.31% | +1.23% | **-0.38%** | 0.502 | 0.680 | +0.89% | 3/6 |
| xgboost | +0.80% | +1.57% | **-0.03%** | 0.502 | 0.974 | +0.84% | 3/6 |
| ridge_fixed | +56.69% | -120.13% | **-442.36%** | 0.527 | 0.000 | +493.58% | 0/6 |
| poly2_fixed | +47.55% | -53.13% | **-96.08%** | 0.424 | 0.000 | +139.06% | 0/6 |
| xgb_fixed | +81.16% | -105.78% | **-16.82%** | 0.509 | 0.000 | +92.96% | 1/6 |
| gru | +10.29% | +2.18% | **-25.55%** | 0.487 | 0.000 | +48.95% | 0/6 |
| gru_fixed | +90.97% | -267.51% | **-152.07%** | 0.454 | 0.000 | +243.28% | 0/6 |

Ranking on test with overfitting flags:

- **xgboost**: test R²oos -0.03%, DM p vs random walk 0.974, vs drift 0.019 · no risk flags
- **ridge**: test R²oos -0.12%, DM p vs random walk 0.917, vs drift 0.632 · no risk flags
- **poly2**: test R²oos -0.38%, DM p vs random walk 0.680, vs drift 0.225 · risk: no better than the constant-drift forecast
- **gru**: test R²oos -25.55%, DM p vs random walk 0.000, vs drift 0.000 · risk: large in-sample vs test gap, validation result did not hold on test, loses to random walk in most half-years, no better than the constant-drift forecast

**Verdict:** no model beats both the random walk and the constant drift significantly without an overfitting flag.

Overfitting probes (fixed settings, no validation brake): ridge_fixed in-sample +51.2% → test -442.4%; poly2_fixed in-sample +43.0% → test -96.1%; xgb_fixed in-sample +76.1% → test -16.8%; gru_fixed in-sample +91.2% → test -152.1%

GRU test R²oos by seed: -27.18%, -25.85%, -26.50%, -27.46%, -27.44%

## Next 30 day return (`r30`, 30 d)

Rows: train 1737, validation 365, test 1060 (2024-01-01 to 2026-11-25) · 189 features

| Model | Train R²oos | Val R²oos | Test R²oos | Test direction hit | Test DM p | Overfit gap | Half-years beating RW |
|---|---|---|---|---|---|---|---|
| zero | +0.00% | +0.00% | **+0.00%** | – | – | +0.00% | 0/6 |
| mean | +0.24% | +6.66% | **-1.35%** | 0.530 | 0.751 | +2.46% | 3/6 |
| ridge | +7.37% | -2.62% | **-1.27%** | 0.530 | 0.781 | +8.51% | 3/6 |
| poly2 | +0.68% | +6.61% | **-1.37%** | 0.530 | 0.748 | +2.94% | 3/6 |
| xgboost | +17.19% | +10.16% | **-1.57%** | 0.530 | 0.716 | +19.56% | 2/6 |
| ridge_fixed | +86.13% | -1393.23% | **-411.72%** | 0.493 | 0.000 | +493.21% | 0/6 |
| poly2_fixed | +69.33% | -148.32% | **-70.19%** | 0.425 | 0.000 | +133.45% | 0/6 |
| xgb_fixed | +95.55% | -87.86% | **-18.88%** | 0.600 | 0.225 | +113.09% | 1/6 |
| gru | +23.17% | +9.78% | **-50.80%** | 0.616 | 0.034 | +128.52% | 1/6 |
| gru_fixed | +97.51% | -94.83% | **-83.30%** | 0.592 | 0.002 | +180.64% | 0/6 |

Ranking on test with overfitting flags:

- **ridge**: test R²oos -1.27%, DM p vs random walk 0.781, vs drift 0.951 · risk: large in-sample vs test gap
- **poly2**: test R²oos -1.37%, DM p vs random walk 0.748, vs drift 0.568 · risk: validation result did not hold on test, no better than the constant-drift forecast
- **xgboost**: test R²oos -1.57%, DM p vs random walk 0.716, vs drift 0.854 · risk: large in-sample vs test gap, validation result did not hold on test, loses to random walk in most half-years, no better than the constant-drift forecast
- **gru**: test R²oos -50.80%, DM p vs random walk 0.034, vs drift 0.046 · risk: large in-sample vs test gap, validation result did not hold on test, loses to random walk in most half-years, unstable across seeds, no better than the constant-drift forecast

**Verdict:** no model beats both the random walk and the constant drift significantly without an overfitting flag.

Overfitting probes (fixed settings, no validation brake): ridge_fixed in-sample +81.5% → test -411.7%; poly2_fixed in-sample +63.3% → test -70.2%; xgb_fixed in-sample +94.2% → test -18.9%; gru_fixed in-sample +97.3% → test -83.3%

GRU test R²oos by seed: -68.86%, -57.82%, -80.40%, -66.38%, -58.39%

## Mean price over next 30 days (drives 50/100/200-day MA forecasts) (`m30`, 30 d)

Rows: train 1737, validation 365, test 1060 (2024-01-01 to 2026-11-25) · 189 features

| Model | Train R²oos | Val R²oos | Test R²oos | Test direction hit | Test DM p | Overfit gap | Half-years beating RW |
|---|---|---|---|---|---|---|---|
| zero | +0.00% | +0.00% | **+0.00%** | – | – | +0.00% | 0/6 |
| mean | +0.47% | +8.10% | **-1.18%** | 0.517 | 0.794 | +2.53% | 3/6 |
| ridge | +6.24% | +2.12% | **-1.24%** | 0.517 | 0.799 | +7.68% | 3/6 |
| poly2 | +0.60% | +8.03% | **-1.17%** | 0.517 | 0.797 | +2.66% | 3/6 |
| xgboost | +6.04% | +8.42% | **-0.40%** | 0.517 | 0.927 | +6.91% | 3/6 |
| ridge_fixed | +85.65% | -796.19% | **-290.09%** | 0.556 | 0.000 | +370.91% | 0/6 |
| poly2_fixed | +66.30% | -67.69% | **-92.74%** | 0.415 | 0.000 | +153.08% | 0/6 |
| xgb_fixed | +95.34% | -132.11% | **-41.31%** | 0.571 | 0.044 | +134.88% | 2/6 |
| gru | +18.73% | +12.94% | **-67.51%** | 0.527 | 0.002 | +138.59% | 0/6 |
| gru_fixed | +98.79% | -213.29% | **-143.30%** | 0.534 | 0.000 | +242.06% | 0/6 |

Ranking on test with overfitting flags:

- **xgboost**: test R²oos -0.40%, DM p vs random walk 0.927, vs drift 0.243 · risk: large in-sample vs test gap, validation result did not hold on test
- **poly2**: test R²oos -1.17%, DM p vs random walk 0.797, vs drift 0.424 · risk: validation result did not hold on test
- **ridge**: test R²oos -1.24%, DM p vs random walk 0.799, vs drift 0.959 · risk: large in-sample vs test gap, no better than the constant-drift forecast
- **gru**: test R²oos -67.51%, DM p vs random walk 0.002, vs drift 0.003 · risk: large in-sample vs test gap, validation result did not hold on test, loses to random walk in most half-years, unstable across seeds, no better than the constant-drift forecast

**Verdict:** no model beats both the random walk and the constant drift significantly without an overfitting flag.

Overfitting probes (fixed settings, no validation brake): ridge_fixed in-sample +80.8% → test -290.1%; poly2_fixed in-sample +60.3% → test -92.7%; xgb_fixed in-sample +93.6% → test -41.3%; gru_fixed in-sample +98.8% → test -143.3%

GRU test R²oos by seed: -85.18%, -65.13%, -96.40%, -92.08%, -66.10%

## Walk-forward check (refit every 91 days, 2020 onwards)

Each quarter the models are re-tuned on the trailing year and refit on all earlier data, then forecast the next quarter. This tests the same models over about 25 different periods instead of one.

**Next 1 day return** · 26 folds, 2020-09-30 to 2026-12-24

| Model | R²oos | DM p vs random walk | DM p vs drift | 2020 | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 |
|---|---|---|---|---|---|---|---|---|---|---|
| zero | **+0.00%** | – | – | +0.0% | +0.0% | +0.0% | +0.0% | +0.0% | +0.0% | +0.0% |
| mean | **-0.11%** | 0.352 | – | +0.0% | -0.0% | -0.5% | +0.3% | +0.3% | -0.2% | -0.4% |
| ridge | **-0.57%** | 0.177 | 0.247 | -0.2% | -0.8% | -0.8% | -1.4% | +0.3% | -0.6% | -0.3% |
| poly2 | **-0.73%** | 0.202 | 0.243 | +0.1% | +0.4% | -2.1% | -1.7% | -0.1% | -0.0% | -2.1% |
| xgboost | **-0.38%** | 0.521 | 0.644 | -1.9% | +0.6% | -1.0% | -0.9% | +0.0% | -0.7% | -1.1% |

**Next 7 day return** · 25 folds, 2020-09-30 to 2026-12-18

| Model | R²oos | DM p vs random walk | DM p vs drift | 2020 | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 |
|---|---|---|---|---|---|---|---|---|---|---|
| zero | **+0.00%** | – | – | +0.0% | +0.0% | +0.0% | +0.0% | +0.0% | +0.0% | +0.0% |
| mean | **-0.81%** | 0.227 | – | +0.2% | -0.7% | -3.1% | +1.6% | +2.2% | -2.1% | -2.9% |
| ridge | **-2.27%** | 0.078 | 0.253 | +1.8% | -4.6% | -2.3% | -4.3% | +2.6% | -3.0% | -2.5% |
| poly2 | **-2.75%** | 0.268 | 0.400 | +2.6% | +1.9% | -5.8% | -17.0% | +0.7% | -1.9% | -3.3% |
| xgboost | **-9.15%** | 0.011 | 0.017 | +4.4% | -3.8% | -15.1% | -43.4% | +1.0% | -4.1% | -3.0% |

**Next 30 day return** · 25 folds, 2020-09-30 to 2026-11-25

| Model | R²oos | DM p vs random walk | DM p vs drift | 2020 | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 |
|---|---|---|---|---|---|---|---|---|---|---|
| zero | **+0.00%** | – | – | +0.0% | +0.0% | +0.0% | +0.0% | +0.0% | +0.0% | +0.0% |
| mean | **-2.92%** | 0.315 | – | +2.7% | -5.2% | -13.7% | +7.8% | +9.6% | -12.2% | -9.1% |
| ridge | **-14.89%** | 0.031 | 0.072 | +3.6% | -20.2% | -2.8% | -103.5% | +10.2% | -19.8% | -6.7% |
| poly2 | **-13.84%** | 0.025 | 0.041 | +2.7% | -6.1% | -57.8% | -26.7% | +7.1% | -15.7% | -10.7% |
| xgboost | **-23.79%** | 0.012 | 0.011 | -2.5% | -71.6% | -10.1% | -5.9% | +5.1% | -53.9% | -8.5% |

**Mean price over next 30 days (drives 50/100/200-day MA forecasts)** · 25 folds, 2020-09-30 to 2026-11-25

| Model | R²oos | DM p vs random walk | DM p vs drift | 2020 | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 |
|---|---|---|---|---|---|---|---|---|---|---|
| zero | **+0.00%** | – | – | +0.0% | +0.0% | +0.0% | +0.0% | +0.0% | +0.0% | +0.0% |
| mean | **-1.92%** | 0.495 | – | +4.6% | -3.4% | -14.1% | +8.7% | +8.8% | -10.5% | -9.6% |
| ridge | **-6.94%** | 0.166 | 0.243 | +5.9% | -16.8% | -0.5% | -28.8% | +8.9% | -15.6% | -7.5% |
| poly2 | **-9.16%** | 0.037 | 0.043 | +5.1% | -6.1% | -34.0% | -21.4% | +5.4% | -10.3% | -9.9% |
| xgboost | **-24.04%** | 0.019 | 0.016 | -1.7% | -50.5% | -12.7% | -61.5% | +6.2% | -34.6% | -10.8% |

## 50/100/200-day moving averages, 30 days ahead

Forecast = known part of the average + 30 predicted days (from the `m30` model). The naive forecast fills the 30 unknown days with today's price.

| Model | MA50 error | MA100 error | MA200 error | MA50 vs naive | MA100 vs naive | MA200 vs naive |
|---|---|---|---|---|---|---|
| gru | 5.10% | 2.58% | 1.33% | 1.324× | 1.318× | 1.307× |
| gru_fixed | 6.07% | 3.10% | 1.61% | 1.577× | 1.584× | 1.581× |
| mean | 3.93% | 1.99% | 1.04% | 1.020× | 1.016× | 1.017× |
| poly2 | 3.93% | 1.99% | 1.04% | 1.020× | 1.016× | 1.017× |
| poly2_fixed | 5.58% | 2.81% | 1.46% | 1.449× | 1.437× | 1.426× |
| ridge | 3.96% | 2.00% | 1.05% | 1.028× | 1.024× | 1.026× |
| ridge_fixed | 8.07% | 4.11% | 2.13% | 2.096× | 2.099× | 2.085× |
| xgb_fixed | 5.09% | 2.56% | 1.34% | 1.322× | 1.308× | 1.309× |
| xgboost | 3.92% | 1.98% | 1.04% | 1.018× | 1.014× | 1.015× |
| zero | 3.85% | 1.96% | 1.02% | 1.000× | 1.000× | 1.000× |

The naive forecast alone already explains MA50 95.8%, MA100 99.0%, MA200 99.8% of the variation in moving-average levels on test, so high R² on moving averages says nothing about skill.

## XGBoost: most used features (gain, final refit)

- `r1`: btc_ma_gap_20, fed_funds_chg_7, news_tone_conflict_lvl, btc_ma_gap_100, cm_exchange_supply_chg_7, ust10y_z365, ust10y_chg_30, gpr_acts_lvl, move_z365, ust10y_yahoo_z365, m2_chg_90, cm_issuance_chg_7
- `r7`: fin_conditions_z365, ust10y_yahoo_lvl, btc_mom_90, emu_us_lvl, fin_conditions_chg_30, fin_conditions_lvl
- `r30`: fin_conditions_z365, move_z365, ust10y_lvl, fed_funds_lvl, ust10y_yahoo_lvl, curve_10y2y_z365, ust10y_yahoo_z365, btc_ma_gap_100, breakeven5y_z365, usd_broad_gap_200, fed_balance_sheet_chg_90, btc_vol_90
- `m30`: ust10y_lvl, fed_balance_sheet_chg_90, fed_funds_lvl, fin_conditions_z365, m2_z365, ust10y_yahoo_lvl, fed_funds_z365, ust2y_chg_7, m2_chg_90, btc_mom_90, eth_ret_30, fin_conditions_lvl

## Data sources

| Series | Source | Kind | Lag (days) | From | To | Status |
|---|---|---|---|---|---|---|
| breakeven5y | FRED (St. Louis Fed) | level | 1 | 2010-01-04 | 2026-12-24 | ok |
| btc | Yahoo Finance | price | 0 | 2014-09-17 | 2026-12-26 | ok |
| btc_volume | Yahoo Finance | count | 0 | 2014-09-17 | 2026-12-26 | ok |
| cm_active_addresses | Coin Metrics community API | count | 1 | 2013-01-01 | 2026-12-25 | ok |
| cm_exchange_inflow | Coin Metrics community API | count | 1 | 2013-01-01 | 2026-12-25 | ok |
| cm_exchange_outflow | Coin Metrics community API | count | 1 | 2013-01-01 | 2026-12-25 | ok |
| cm_exchange_supply | Coin Metrics community API | count | 1 | 2013-01-01 | 2026-12-25 | ok |
| cm_hashrate | Coin Metrics community API | count | 1 | 2013-01-01 | 2026-12-25 | ok |
| cm_issuance | Coin Metrics community API | count | 1 | 2013-01-01 | 2026-12-25 | ok |
| cm_mvrv | Coin Metrics community API | level | 1 | 2013-01-01 | 2026-12-25 | ok |
| cm_price | Coin Metrics community API | price | 1 | 2013-01-01 | 2026-12-25 | ok |
| cm_tx_count | Coin Metrics community API | count | 1 | 2013-01-01 | 2026-12-25 | ok |
| coin | Yahoo Finance | price | 0 | 2021-04-14 | 2026-12-24 | ok |
| curve_10y2y | FRED (St. Louis Fed) | level | 1 | 2010-01-04 | 2026-12-24 | ok |
| dxy | Yahoo Finance | price | 0 | 2013-01-02 | 2026-12-24 | ok |
| emu_us | FRED (St. Louis Fed) | level | 1 | 2010-01-01 | 2026-12-24 | ok |
| epu_us | FRED (St. Louis Fed) | level | 1 | 2010-01-01 | 2026-12-24 | ok |
| eth | Yahoo Finance | price | 0 | 2017-11-09 | 2026-12-26 | ok |
| fear_greed | alternative.me | level | 0 | 2018-02-01 | 2026-12-26 | ok |
| fed_balance_sheet | FRED (St. Louis Fed) | count | 2 | 2010-01-06 | 2026-12-16 | ok |
| fed_funds | FRED (St. Louis Fed) | level | 1 | 2010-01-01 | 2026-12-22 | ok |
| fin_conditions | FRED (St. Louis Fed) | level | 7 | 2010-01-01 | 2026-12-18 | ok |
| funding_rate | Binance or BitMEX | | | | | failed: RuntimeError: binance: Binance HTTP 451; bitmex: BitMEX HTTP 403 |
| gold | Yahoo Finance | price | 0 | 2013-01-02 | 2026-12-24 | ok |
| gpr | Caldara & Iacoviello GPR | level | 1 | 2010-01-01 | 2026-12-21 | ok |
| gpr_acts | Caldara & Iacoviello GPR | level | 1 | 2010-01-01 | 2026-12-21 | ok |
| gpr_threats | Caldara & Iacoviello GPR | level | 1 | 2010-01-01 | 2026-12-21 | ok |
| hy_spread | FRED (St. Louis Fed) | level | 1 | 2023-12-26 | 2026-12-23 | ok |
| m2 | FRED (St. Louis Fed) | count | 60 | 2010-01-01 | 2026-11-01 | ok |
| move | Yahoo Finance | level | 0 | 2013-01-02 | 2026-12-24 | ok |
| mstr | Yahoo Finance | price | 0 | 2013-01-02 | 2026-12-24 | ok |
| nasdaq | Yahoo Finance | price | 0 | 2013-01-02 | 2026-12-24 | ok |
| news_tone_bitcoin | GDELT 2.0 DOC API | level | 1 | 2017-01-01 | 2026-12-26 | ok |
| news_tone_conflict | GDELT 2.0 DOC API | level | 1 | 2017-01-01 | 2026-12-26 | ok |
| news_tone_macro | GDELT 2.0 DOC API | level | 1 | 2017-01-01 | 2026-12-26 | ok |
| news_volume_bitcoin | GDELT 2.0 DOC API | count | 1 | 2017-01-01 | 2026-12-26 | ok |
| oil | Yahoo Finance | price | 0 | 2013-01-02 | 2026-12-24 | ok |
| reverse_repo | FRED (St. Louis Fed) | count | 1 | 2010-08-12 | 2026-12-24 | ok |
| sp500 | Yahoo Finance | price | 0 | 2013-01-02 | 2026-12-24 | ok |
| stablecoin_supply | DefiLlama | count | 1 | 2017-11-29 | 2026-12-26 | ok |
| treasury_account | FRED (St. Louis Fed) | count | 2 | 2010-01-06 | 2026-12-16 | ok |
| usd_broad | FRED (St. Louis Fed) | price | 1 | 2010-01-04 | 2026-12-18 | ok |
| ust10y | FRED (St. Louis Fed) | level | 1 | 2010-01-04 | 2026-12-22 | ok |
| ust10y_yahoo | Yahoo Finance | level | 0 | 2013-01-02 | 2026-12-24 | ok |
| ust2y | FRED (St. Louis Fed) | level | 1 | 2010-01-04 | 2026-12-22 | ok |
| vix | Yahoo Finance | level | 0 | 2013-01-02 | 2026-12-24 | ok |
| wiki_bitcoin | Wikimedia pageviews | count | 1 | 2015-07-01 | 2026-12-24 | ok |
| wiki_crypto | Wikimedia pageviews | count | 1 | 2015-07-01 | 2026-12-25 | ok |

Lag is the number of days a value is held back before the model may use it, so that only data that was public at the time enters each prediction.
