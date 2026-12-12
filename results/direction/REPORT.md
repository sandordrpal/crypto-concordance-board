# Bitcoin model comparison: train, validate, test

Run: 2026-12-12 17:47 UTC · data collected 2026-12-12T17:23:39+00:00 · 43 of 48 series loaded · price base `btc` · runtime 16.1 min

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

Rows: train 1766, validation 365, test 1075 (2024-01-01 to 2026-12-10) · 173 features

| Model | Train R²oos | Val R²oos | Test R²oos | Test direction hit | Test DM p | Overfit gap | Half-years beating RW |
|---|---|---|---|---|---|---|---|
| zero | +0.00% | +0.00% | **+0.00%** | – | – | +0.00% | 0/6 |
| mean | +0.00% | +0.23% | **-0.05%** | 0.500 | 0.735 | +0.08% | 3/6 |
| ridge | +0.45% | -0.26% | **+0.02%** | 0.500 | 0.909 | +0.43% | 3/6 |
| poly2 | +0.01% | +0.22% | **-0.05%** | 0.500 | 0.742 | +0.08% | 3/6 |
| xgboost | +1.51% | +0.37% | **-0.13%** | 0.497 | 0.536 | +1.53% | 1/6 |
| ridge_fixed | +16.22% | -84.65% | **-198.99%** | 0.516 | 0.000 | +212.54% | 0/6 |
| poly2_fixed | +18.06% | -85.71% | **-22.35%** | 0.494 | 0.000 | +38.71% | 0/6 |
| xgb_fixed | +45.28% | -15.98% | **-3.49%** | 0.502 | 0.072 | +44.13% | 0/6 |
| gru | +2.45% | +0.37% | **-3.00%** | 0.500 | 0.010 | +6.41% | 0/6 |
| gru_fixed | +35.55% | -80.56% | **-56.47%** | 0.512 | 0.000 | +92.11% | 0/6 |

Ranking on test with overfitting flags:

- **ridge**: test R²oos +0.02%, DM p vs random walk 0.909, vs drift 0.505 · no risk flags
- **poly2**: test R²oos -0.05%, DM p vs random walk 0.742, vs drift 0.102 · no risk flags
- **xgboost**: test R²oos -0.13%, DM p vs random walk 0.536, vs drift 0.536 · risk: loses to random walk in most half-years, no better than the constant-drift forecast
- **gru**: test R²oos -3.00%, DM p vs random walk 0.010, vs drift 0.007 · risk: large in-sample vs test gap, loses to random walk in most half-years, no better than the constant-drift forecast

**Verdict:** no model beats both the random walk and the constant drift significantly without an overfitting flag.

Overfitting probes (fixed settings, no validation brake): ridge_fixed in-sample +13.5% → test -199.0%; poly2_fixed in-sample +16.4% → test -22.3%; xgb_fixed in-sample +40.6% → test -3.5%; gru_fixed in-sample +35.6% → test -56.5%

GRU test R²oos by seed: -4.26%, -4.01%, -3.05%, -2.61%, -3.06%

## Next 7 day return (`r7`, 7 d)

Rows: train 1760, validation 365, test 1069 (2024-01-01 to 2026-12-04) · 173 features

| Model | Train R²oos | Val R²oos | Test R²oos | Test direction hit | Test DM p | Overfit gap | Half-years beating RW |
|---|---|---|---|---|---|---|---|
| zero | +0.00% | +0.00% | **+0.00%** | – | – | +0.00% | 0/6 |
| mean | +0.03% | +1.24% | **-0.37%** | 0.503 | 0.692 | +0.58% | 3/6 |
| ridge | +2.24% | -1.17% | **-0.01%** | 0.501 | 0.990 | +2.20% | 3/6 |
| poly2 | +0.05% | +1.20% | **-0.36%** | 0.503 | 0.699 | +0.59% | 3/6 |
| xgboost | +1.79% | +1.49% | **+0.22%** | 0.499 | 0.806 | +1.62% | 3/6 |
| ridge_fixed | +53.27% | -119.19% | **-799.55%** | 0.533 | 0.000 | +846.70% | 0/6 |
| poly2_fixed | +42.18% | -78.56% | **-41.77%** | 0.485 | 0.000 | +80.88% | 0/6 |
| xgb_fixed | +79.99% | -109.28% | **-27.51%** | 0.512 | 0.000 | +103.06% | 0/6 |
| gru | +9.66% | +3.46% | **-30.49%** | 0.520 | 0.000 | +51.75% | 0/6 |
| gru_fixed | +91.06% | -133.22% | **-131.42%** | 0.472 | 0.000 | +222.49% | 0/6 |

Ranking on test with overfitting flags:

- **xgboost**: test R²oos +0.22%, DM p vs random walk 0.806, vs drift 0.021 · no risk flags
- **ridge**: test R²oos -0.01%, DM p vs random walk 0.990, vs drift 0.486 · no risk flags
- **poly2**: test R²oos -0.36%, DM p vs random walk 0.699, vs drift 0.036 · no risk flags
- **gru**: test R²oos -30.49%, DM p vs random walk 0.000, vs drift 0.000 · risk: large in-sample vs test gap, validation result did not hold on test, loses to random walk in most half-years, unstable across seeds, no better than the constant-drift forecast

**Verdict:** no model beats both the random walk and the constant drift significantly without an overfitting flag.

Overfitting probes (fixed settings, no validation brake): ridge_fixed in-sample +47.1% → test -799.5%; poly2_fixed in-sample +39.1% → test -41.8%; xgb_fixed in-sample +75.5% → test -27.5%; gru_fixed in-sample +91.1% → test -131.4%

GRU test R²oos by seed: -32.80%, -33.99%, -35.24%, -28.79%, -27.84%

## Next 30 day return (`r30`, 30 d)

Rows: train 1737, validation 365, test 1046 (2024-01-01 to 2026-11-11) · 173 features

| Model | Train R²oos | Val R²oos | Test R²oos | Test direction hit | Test DM p | Overfit gap | Half-years beating RW |
|---|---|---|---|---|---|---|---|
| zero | +0.00% | +0.00% | **+0.00%** | – | – | +0.00% | 0/6 |
| mean | +0.24% | +6.66% | **-0.57%** | 0.537 | 0.893 | +1.69% | 3/6 |
| ridge | +6.98% | -2.79% | **-1.17%** | 0.537 | 0.810 | +8.01% | 3/6 |
| poly2 | +0.64% | +6.63% | **-0.57%** | 0.537 | 0.894 | +2.10% | 3/6 |
| xgboost | +3.69% | +8.49% | **-1.04%** | 0.537 | 0.832 | +5.30% | 3/6 |
| ridge_fixed | +84.58% | -880.86% | **-401.55%** | 0.564 | 0.000 | +479.92% | 0/6 |
| poly2_fixed | +67.76% | -185.66% | **-49.65%** | 0.483 | 0.000 | +108.18% | 0/6 |
| xgb_fixed | +95.33% | -129.30% | **-22.03%** | 0.599 | 0.167 | +116.07% | 1/6 |
| gru | +24.07% | +15.44% | **-45.10%** | 0.586 | 0.018 | +121.35% | 0/6 |
| gru_fixed | +97.43% | -85.06% | **-65.02%** | 0.571 | 0.001 | +162.41% | 1/6 |

Ranking on test with overfitting flags:

- **poly2**: test R²oos -0.57%, DM p vs random walk 0.894, vs drift 0.915 · risk: validation result did not hold on test
- **xgboost**: test R²oos -1.04%, DM p vs random walk 0.832, vs drift 0.463 · risk: large in-sample vs test gap, validation result did not hold on test, no better than the constant-drift forecast
- **ridge**: test R²oos -1.17%, DM p vs random walk 0.810, vs drift 0.588 · risk: large in-sample vs test gap, no better than the constant-drift forecast
- **gru**: test R²oos -45.10%, DM p vs random walk 0.018, vs drift 0.023 · risk: large in-sample vs test gap, validation result did not hold on test, loses to random walk in most half-years, unstable across seeds, no better than the constant-drift forecast

**Verdict:** no model beats both the random walk and the constant drift significantly without an overfitting flag.

Overfitting probes (fixed settings, no validation brake): ridge_fixed in-sample +78.4% → test -401.5%; poly2_fixed in-sample +58.5% → test -49.7%; xgb_fixed in-sample +94.0% → test -22.0%; gru_fixed in-sample +97.4% → test -65.0%

GRU test R²oos by seed: -46.81%, -52.72%, -71.28%, -50.57%, -63.87%

## Mean price over next 30 days (drives 50/100/200-day MA forecasts) (`m30`, 30 d)

Rows: train 1737, validation 365, test 1046 (2024-01-01 to 2026-11-11) · 173 features

| Model | Train R²oos | Val R²oos | Test R²oos | Test direction hit | Test DM p | Overfit gap | Half-years beating RW |
|---|---|---|---|---|---|---|---|
| zero | +0.00% | +0.00% | **+0.00%** | – | – | +0.00% | 0/6 |
| mean | +0.47% | +8.10% | **-0.25%** | 0.524 | 0.957 | +1.60% | 3/6 |
| ridge | +5.84% | +1.83% | **-0.76%** | 0.524 | 0.883 | +6.77% | 3/6 |
| poly2 | +0.84% | +8.02% | **-0.22%** | 0.524 | 0.961 | +1.96% | 3/6 |
| xgboost | +7.39% | +7.64% | **-0.49%** | 0.524 | 0.926 | +7.78% | 4/6 |
| ridge_fixed | +83.55% | -355.65% | **-582.84%** | 0.562 | 0.000 | +660.38% | 0/6 |
| poly2_fixed | +64.30% | -97.11% | **-44.29%** | 0.472 | 0.000 | +100.36% | 0/6 |
| xgb_fixed | +95.21% | -142.62% | **-40.41%** | 0.555 | 0.041 | +133.95% | 1/6 |
| gru | +21.09% | +15.30% | **-53.11%** | 0.527 | 0.001 | +120.31% | 0/6 |
| gru_fixed | +98.71% | -162.51% | **-115.41%** | 0.519 | 0.000 | +214.13% | 0/6 |

Ranking on test with overfitting flags:

- **poly2**: test R²oos -0.22%, DM p vs random walk 0.961, vs drift 0.635 · risk: validation result did not hold on test
- **xgboost**: test R²oos -0.49%, DM p vs random walk 0.926, vs drift 0.846 · risk: large in-sample vs test gap, validation result did not hold on test, no better than the constant-drift forecast
- **ridge**: test R²oos -0.76%, DM p vs random walk 0.883, vs drift 0.637 · risk: large in-sample vs test gap, no better than the constant-drift forecast
- **gru**: test R²oos -53.11%, DM p vs random walk 0.001, vs drift 0.001 · risk: large in-sample vs test gap, validation result did not hold on test, loses to random walk in most half-years, unstable across seeds, no better than the constant-drift forecast

**Verdict:** no model beats both the random walk and the constant drift significantly without an overfitting flag.

Overfitting probes (fixed settings, no validation brake): ridge_fixed in-sample +77.5% → test -582.8%; poly2_fixed in-sample +56.1% → test -44.3%; xgb_fixed in-sample +93.5% → test -40.4%; gru_fixed in-sample +98.7% → test -115.4%

GRU test R²oos by seed: -53.37%, -70.13%, -63.71%, -60.39%, -64.99%

## Walk-forward check (refit every 91 days, 2020 onwards)

Each quarter the models are re-tuned on the trailing year and refit on all earlier data, then forecast the next quarter. This tests the same models over about 25 different periods instead of one.

**Next 1 day return** · 25 folds, 2020-09-30 to 2026-12-10

| Model | R²oos | DM p vs random walk | DM p vs drift | 2020 | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 |
|---|---|---|---|---|---|---|---|---|---|---|
| zero | **+0.00%** | – | – | +0.0% | +0.0% | +0.0% | +0.0% | +0.0% | +0.0% | +0.0% |
| mean | **-0.11%** | 0.340 | – | +0.0% | -0.0% | -0.5% | +0.3% | +0.3% | -0.2% | -0.4% |
| ridge | **-0.85%** | 0.074 | 0.110 | +0.7% | -1.7% | -0.9% | -1.4% | +0.3% | -0.6% | -0.3% |
| poly2 | **-0.59%** | 0.129 | 0.192 | +0.6% | +0.5% | -2.6% | -0.0% | -0.5% | -0.3% | -1.3% |
| xgboost | **-1.49%** | 0.040 | 0.057 | +1.5% | -0.9% | -3.3% | -2.2% | -0.9% | -0.7% | -1.8% |

**Next 7 day return** · 25 folds, 2020-09-30 to 2026-12-04

| Model | R²oos | DM p vs random walk | DM p vs drift | 2020 | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 |
|---|---|---|---|---|---|---|---|---|---|---|
| zero | **+0.00%** | – | – | +0.0% | +0.0% | +0.0% | +0.0% | +0.0% | +0.0% | +0.0% |
| mean | **-0.82%** | 0.225 | – | +0.2% | -0.7% | -3.1% | +1.6% | +2.2% | -2.1% | -3.0% |
| ridge | **-2.78%** | 0.039 | 0.148 | +2.0% | -4.9% | -4.1% | -4.8% | +2.8% | -3.4% | -2.8% |
| poly2 | **-6.08%** | 0.010 | 0.023 | +2.3% | -1.6% | -12.3% | -23.0% | -1.7% | -1.8% | -3.4% |
| xgboost | **-9.41%** | 0.010 | 0.017 | +3.7% | -4.2% | -16.1% | -41.3% | +1.8% | -8.3% | -2.4% |

**Next 30 day return** · 25 folds, 2020-09-30 to 2026-11-11

| Model | R²oos | DM p vs random walk | DM p vs drift | 2020 | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 |
|---|---|---|---|---|---|---|---|---|---|---|
| zero | **+0.00%** | – | – | +0.0% | +0.0% | +0.0% | +0.0% | +0.0% | +0.0% | +0.0% |
| mean | **-2.72%** | 0.353 | – | +2.7% | -5.2% | -13.7% | +7.8% | +9.6% | -12.2% | -8.4% |
| ridge | **-16.31%** | 0.016 | 0.035 | +3.8% | -19.7% | -20.1% | -85.7% | +10.9% | -24.4% | -8.2% |
| poly2 | **-23.51%** | 0.005 | 0.006 | +2.9% | -24.7% | -86.3% | -29.3% | +7.9% | -19.8% | -11.2% |
| xgboost | **-29.31%** | 0.012 | 0.009 | -4.6% | -86.8% | -13.7% | -22.5% | +8.9% | -42.6% | -8.3% |

**Mean price over next 30 days (drives 50/100/200-day MA forecasts)** · 25 folds, 2020-09-30 to 2026-11-11

| Model | R²oos | DM p vs random walk | DM p vs drift | 2020 | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 |
|---|---|---|---|---|---|---|---|---|---|---|
| zero | **+0.00%** | – | – | +0.0% | +0.0% | +0.0% | +0.0% | +0.0% | +0.0% | +0.0% |
| mean | **-1.68%** | 0.553 | – | +4.6% | -3.4% | -14.1% | +8.7% | +8.8% | -10.5% | -8.7% |
| ridge | **-7.45%** | 0.107 | 0.112 | +6.1% | -19.2% | -7.4% | -15.4% | +9.6% | -20.3% | -8.5% |
| poly2 | **-19.09%** | 0.006 | 0.005 | +4.9% | -31.9% | -51.8% | -26.6% | +8.0% | -14.3% | -9.2% |
| xgboost | **-25.24%** | 0.023 | 0.018 | +2.7% | -56.2% | -12.5% | -64.6% | +7.1% | -40.9% | -8.4% |

## 50/100/200-day moving averages, 30 days ahead

Forecast = known part of the average + 30 predicted days (from the `m30` model). The naive forecast fills the 30 unknown days with today's price.

| Model | MA50 error | MA100 error | MA200 error | MA50 vs naive | MA100 vs naive | MA200 vs naive |
|---|---|---|---|---|---|---|
| gru | 4.78% | 2.44% | 1.27% | 1.270× | 1.270× | 1.268× |
| gru_fixed | 5.63% | 2.89% | 1.52% | 1.493× | 1.504× | 1.514× |
| mean | 3.83% | 1.95% | 1.02% | 1.018× | 1.014× | 1.015× |
| poly2 | 3.83% | 1.95% | 1.02% | 1.017× | 1.014× | 1.015× |
| poly2_fixed | 4.83% | 2.47% | 1.29% | 1.282× | 1.282× | 1.282× |
| ridge | 3.87% | 1.97% | 1.03% | 1.027× | 1.023× | 1.025× |
| ridge_fixed | 9.63% | 4.95% | 2.62% | 2.557× | 2.572× | 2.603× |
| xgb_fixed | 4.94% | 2.49% | 1.30% | 1.312× | 1.295× | 1.294× |
| xgboost | 3.86% | 1.96% | 1.03% | 1.025× | 1.021× | 1.022× |
| zero | 3.77% | 1.92% | 1.01% | 1.000× | 1.000× | 1.000× |

The naive forecast alone already explains MA50 95.9%, MA100 99.0%, MA200 99.8% of the variation in moving-average levels on test, so high R² on moving averages says nothing about skill.

## XGBoost: most used features (gain, final refit)

- `r1`: btc_ma_gap_20, cm_tx_count_z365, fed_funds_chg_7, vix_z365, nasdaq_ret_7, ust10y_chg_30, reverse_repo_chg_30, ust10y_z365, epu_us_lvl, cm_exchange_supply_chg_7, wiki_crypto_z365, ust10y_yahoo_z365
- `r7`: epu_us_lvl, fed_funds_chg_7, fin_conditions_z365, vix_lvl, btc_vol_90, eth_gap_200, fed_funds_z365, epu_us_chg_30, fin_conditions_chg_30, epu_us_chg_7, wiki_crypto_chg_7, cm_issuance_z365
- `r30`: ust10y_lvl, fed_funds_lvl, fed_balance_sheet_z365, treasury_account_chg_90
- `m30`: fin_conditions_z365, epu_us_lvl, btc_ma_gap_100, breakeven5y_lvl, fed_funds_z365, fed_balance_sheet_chg_90, ust10y_yahoo_lvl, fed_funds_lvl, ust10y_lvl, breakeven5y_z365, fin_conditions_lvl, btc_vol_90

## Data sources

| Series | Source | Kind | Lag (days) | From | To | Status |
|---|---|---|---|---|---|---|
| breakeven5y | FRED (St. Louis Fed) | level | 1 | 2010-01-04 | 2026-12-11 | ok |
| btc | Yahoo Finance | price | 0 | 2014-09-17 | 2026-12-12 | ok |
| btc_volume | Yahoo Finance | count | 0 | 2014-09-17 | 2026-12-12 | ok |
| cm_active_addresses | Coin Metrics community API | count | 1 | 2013-01-01 | 2026-12-11 | ok |
| cm_exchange_inflow | Coin Metrics community API | count | 1 | 2013-01-01 | 2026-12-11 | ok |
| cm_exchange_outflow | Coin Metrics community API | count | 1 | 2013-01-01 | 2026-12-11 | ok |
| cm_exchange_supply | Coin Metrics community API | count | 1 | 2013-01-01 | 2026-12-11 | ok |
| cm_hashrate | Coin Metrics community API | count | 1 | 2013-01-01 | 2026-12-11 | ok |
| cm_issuance | Coin Metrics community API | count | 1 | 2013-01-01 | 2026-12-11 | ok |
| cm_mvrv | Coin Metrics community API | level | 1 | 2013-01-01 | 2026-12-11 | ok |
| cm_price | Coin Metrics community API | price | 1 | 2013-01-01 | 2026-12-11 | ok |
| cm_tx_count | Coin Metrics community API | count | 1 | 2013-01-01 | 2026-12-11 | ok |
| coin | Yahoo Finance | price | 0 | 2021-04-14 | 2026-12-11 | ok |
| curve_10y2y | FRED (St. Louis Fed) | level | 1 | 2010-01-04 | 2026-12-11 | ok |
| dxy | Yahoo Finance | price | 0 | 2013-01-02 | 2026-12-11 | ok |
| emu_us | FRED (St. Louis Fed) | level | 1 | 2010-01-01 | 2026-12-10 | ok |
| epu_us | FRED (St. Louis Fed) | level | 1 | 2010-01-01 | 2026-12-10 | ok |
| eth | Yahoo Finance | price | 0 | 2017-11-09 | 2026-12-12 | ok |
| fear_greed | alternative.me | level | 0 | 2018-02-01 | 2026-12-12 | ok |
| fed_balance_sheet | FRED (St. Louis Fed) | count | 2 | 2010-01-06 | 2026-12-09 | ok |
| fed_funds | FRED (St. Louis Fed) | level | 1 | 2010-01-01 | 2026-12-10 | ok |
| fin_conditions | FRED (St. Louis Fed) | level | 7 | 2010-01-01 | 2026-12-04 | ok |
| funding_rate | Binance or BitMEX | | | | | failed: RuntimeError: binance: Binance HTTP 451; bitmex: BitMEX HTTP 403 |
| gold | Yahoo Finance | price | 0 | 2013-01-02 | 2026-12-11 | ok |
| gpr | Caldara & Iacoviello GPR | level | 1 | 2010-01-01 | 2026-12-07 | ok |
| gpr_acts | Caldara & Iacoviello GPR | level | 1 | 2010-01-01 | 2026-12-07 | ok |
| gpr_threats | Caldara & Iacoviello GPR | level | 1 | 2010-01-01 | 2026-12-07 | ok |
| hy_spread | FRED (St. Louis Fed) | level | 1 | 2023-12-12 | 2026-12-10 | ok |
| m2 | FRED (St. Louis Fed) | count | 60 | 2010-01-01 | 2026-10-01 | ok |
| move | Yahoo Finance | level | 0 | 2013-01-02 | 2026-12-11 | ok |
| mstr | Yahoo Finance | price | 0 | 2013-01-02 | 2026-12-11 | ok |
| nasdaq | Yahoo Finance | price | 0 | 2013-01-02 | 2026-12-11 | ok |
| news_tone_bitcoin | GDELT | | | | | failed: RuntimeError: GDELT rate limit persisted |
| news_tone_conflict | GDELT | | | | | failed: RuntimeError: GDELT rate limit persisted |
| news_tone_macro | GDELT | | | | | failed: RuntimeError: GDELT rate limit persisted |
| news_volume_bitcoin | GDELT | | | | | failed: RuntimeError: GDELT rate limit persisted |
| oil | Yahoo Finance | price | 0 | 2013-01-02 | 2026-12-11 | ok |
| reverse_repo | FRED (St. Louis Fed) | count | 1 | 2010-08-12 | 2026-12-11 | ok |
| sp500 | Yahoo Finance | price | 0 | 2013-01-02 | 2026-12-11 | ok |
| stablecoin_supply | DefiLlama | count | 1 | 2017-11-29 | 2026-12-12 | ok |
| treasury_account | FRED (St. Louis Fed) | count | 2 | 2010-01-06 | 2026-12-09 | ok |
| usd_broad | FRED (St. Louis Fed) | price | 1 | 2010-01-04 | 2026-12-04 | ok |
| ust10y | FRED (St. Louis Fed) | level | 1 | 2010-01-04 | 2026-12-10 | ok |
| ust10y_yahoo | Yahoo Finance | level | 0 | 2013-01-02 | 2026-12-11 | ok |
| ust2y | FRED (St. Louis Fed) | level | 1 | 2010-01-04 | 2026-12-10 | ok |
| vix | Yahoo Finance | level | 0 | 2013-01-02 | 2026-12-11 | ok |
| wiki_bitcoin | Wikimedia pageviews | count | 1 | 2015-07-01 | 2026-12-11 | ok |
| wiki_crypto | Wikimedia pageviews | count | 1 | 2015-07-01 | 2026-12-11 | ok |

Lag is the number of days a value is held back before the model may use it, so that only data that was public at the time enters each prediction.
