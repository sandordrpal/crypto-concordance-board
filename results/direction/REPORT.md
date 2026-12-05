# Bitcoin model comparison: train, validate, test

Run: 2026-12-05 11:22 UTC · data collected 2026-12-05T10:58:28+00:00 · 47 of 48 series loaded · price base `btc` · runtime 18.0 min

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

Rows: train 1766, validation 365, test 1068 (2024-01-01 to 2026-12-03) · 189 features

| Model | Train R²oos | Val R²oos | Test R²oos | Test direction hit | Test DM p | Overfit gap | Half-years beating RW |
|---|---|---|---|---|---|---|---|
| zero | +0.00% | +0.00% | **+0.00%** | – | – | +0.00% | 0/6 |
| mean | +0.00% | +0.23% | **-0.06%** | 0.499 | 0.702 | +0.09% | 3/6 |
| ridge | +0.49% | -0.25% | **+0.01%** | 0.503 | 0.974 | +0.48% | 3/6 |
| poly2 | +4.84% | +0.69% | **-0.21%** | 0.492 | 0.741 | +4.99% | 3/6 |
| xgboost | +1.99% | +0.37% | **-0.03%** | 0.488 | 0.882 | +2.03% | 4/6 |
| ridge_fixed | +17.57% | -76.98% | **-124.00%** | 0.535 | 0.000 | +139.14% | 0/6 |
| poly2_fixed | +19.67% | -80.57% | **-33.38%** | 0.489 | 0.000 | +51.24% | 0/6 |
| xgb_fixed | +46.62% | -17.02% | **-3.59%** | 0.509 | 0.063 | +45.74% | 1/6 |
| gru | +2.44% | -1.46% | **-2.97%** | 0.505 | 0.009 | +6.58% | 0/6 |
| gru_fixed | +33.54% | -65.97% | **-51.01%** | 0.522 | 0.000 | +86.43% | 0/6 |

Ranking on test with overfitting flags:

- **ridge**: test R²oos +0.01%, DM p vs random walk 0.974, vs drift 0.556 · no risk flags
- **xgboost**: test R²oos -0.03%, DM p vs random walk 0.882, vs drift 0.859 · no risk flags
- **poly2**: test R²oos -0.21%, DM p vs random walk 0.741, vs drift 0.802 · risk: no better than the constant-drift forecast
- **gru**: test R²oos -2.97%, DM p vs random walk 0.009, vs drift 0.006 · risk: large in-sample vs test gap, loses to random walk in most half-years, no better than the constant-drift forecast

**Verdict:** no model beats both the random walk and the constant drift significantly without an overfitting flag.

Overfitting probes (fixed settings, no validation brake): ridge_fixed in-sample +15.1% → test -124.0%; poly2_fixed in-sample +17.9% → test -33.4%; xgb_fixed in-sample +42.1% → test -3.6%; gru_fixed in-sample +35.4% → test -51.0%

GRU test R²oos by seed: -3.83%, -2.94%, -2.80%, -3.77%, -3.48%

## Next 7 day return (`r7`, 7 d)

Rows: train 1760, validation 365, test 1062 (2024-01-01 to 2026-11-27) · 189 features

| Model | Train R²oos | Val R²oos | Test R²oos | Test direction hit | Test DM p | Overfit gap | Half-years beating RW |
|---|---|---|---|---|---|---|---|
| zero | +0.00% | +0.00% | **+0.00%** | – | – | +0.00% | 0/6 |
| mean | +0.03% | +1.24% | **-0.13%** | 0.506 | 0.889 | +0.35% | 3/6 |
| ridge | +2.39% | -1.03% | **-0.05%** | 0.504 | 0.965 | +2.42% | 3/6 |
| poly2 | +0.31% | +1.23% | **-0.16%** | 0.506 | 0.870 | +0.66% | 3/6 |
| xgboost | +0.80% | +1.57% | **+0.11%** | 0.506 | 0.910 | +0.77% | 3/6 |
| ridge_fixed | +56.68% | -120.63% | **-471.87%** | 0.520 | 0.000 | +523.06% | 0/6 |
| poly2_fixed | +47.55% | -53.13% | **-99.43%** | 0.428 | 0.000 | +142.40% | 0/6 |
| xgb_fixed | +81.30% | -113.91% | **-19.94%** | 0.515 | 0.000 | +96.48% | 0/6 |
| gru | +10.29% | +2.18% | **-25.34%** | 0.490 | 0.000 | +48.73% | 0/6 |
| gru_fixed | +90.97% | -267.55% | **-149.25%** | 0.460 | 0.000 | +240.45% | 0/6 |

Ranking on test with overfitting flags:

- **xgboost**: test R²oos +0.11%, DM p vs random walk 0.910, vs drift 0.083 · no risk flags
- **ridge**: test R²oos -0.05%, DM p vs random walk 0.965, vs drift 0.872 · no risk flags
- **poly2**: test R²oos -0.16%, DM p vs random walk 0.870, vs drift 0.284 · risk: no better than the constant-drift forecast
- **gru**: test R²oos -25.34%, DM p vs random walk 0.000, vs drift 0.000 · risk: large in-sample vs test gap, validation result did not hold on test, loses to random walk in most half-years, no better than the constant-drift forecast

**Verdict:** no model beats both the random walk and the constant drift significantly without an overfitting flag.

Overfitting probes (fixed settings, no validation brake): ridge_fixed in-sample +51.2% → test -471.9%; poly2_fixed in-sample +43.0% → test -99.4%; xgb_fixed in-sample +76.5% → test -19.9%; gru_fixed in-sample +91.2% → test -149.2%

GRU test R²oos by seed: -26.61%, -26.13%, -24.96%, -28.81%, -27.14%

## Next 30 day return (`r30`, 30 d)

Rows: train 1737, validation 365, test 1039 (2024-01-01 to 2026-11-04) · 189 features

| Model | Train R²oos | Val R²oos | Test R²oos | Test direction hit | Test DM p | Overfit gap | Half-years beating RW |
|---|---|---|---|---|---|---|---|
| zero | +0.00% | +0.00% | **+0.00%** | – | – | +0.00% | 0/6 |
| mean | +0.24% | +6.66% | **+0.08%** | 0.541 | 0.986 | +1.04% | 3/6 |
| ridge | +7.37% | -2.62% | **-0.32%** | 0.541 | 0.950 | +7.55% | 4/6 |
| poly2 | +0.68% | +6.61% | **+0.08%** | 0.541 | 0.985 | +1.49% | 3/6 |
| xgboost | +17.19% | +10.14% | **-0.20%** | 0.541 | 0.965 | +18.18% | 3/6 |
| ridge_fixed | +86.12% | -1397.77% | **-462.93%** | 0.504 | 0.000 | +544.40% | 0/6 |
| poly2_fixed | +69.33% | -148.04% | **-66.67%** | 0.429 | 0.000 | +129.93% | 0/6 |
| xgb_fixed | +95.55% | -81.05% | **-24.54%** | 0.584 | 0.114 | +118.69% | 1/6 |
| gru | +23.17% | +9.79% | **-57.81%** | 0.620 | 0.029 | +135.54% | 1/6 |
| gru_fixed | +97.51% | -94.87% | **-92.94%** | 0.596 | 0.002 | +190.28% | 0/6 |

Ranking on test with overfitting flags:

- **poly2**: test R²oos +0.08%, DM p vs random walk 0.985, vs drift 0.908 · risk: validation result did not hold on test
- **xgboost**: test R²oos -0.20%, DM p vs random walk 0.965, vs drift 0.836 · risk: large in-sample vs test gap, validation result did not hold on test, no better than the constant-drift forecast
- **ridge**: test R²oos -0.32%, DM p vs random walk 0.950, vs drift 0.749 · risk: large in-sample vs test gap, no better than the constant-drift forecast
- **gru**: test R²oos -57.81%, DM p vs random walk 0.029, vs drift 0.032 · risk: large in-sample vs test gap, validation result did not hold on test, loses to random walk in most half-years, unstable across seeds, no better than the constant-drift forecast

**Verdict:** no model beats both the random walk and the constant drift significantly without an overfitting flag.

Overfitting probes (fixed settings, no validation brake): ridge_fixed in-sample +81.5% → test -462.9%; poly2_fixed in-sample +63.3% → test -66.7%; xgb_fixed in-sample +94.2% → test -24.5%; gru_fixed in-sample +97.3% → test -92.9%

GRU test R²oos by seed: -75.64%, -70.08%, -88.70%, -75.11%, -67.96%

## Mean price over next 30 days (drives 50/100/200-day MA forecasts) (`m30`, 30 d)

Rows: train 1737, validation 365, test 1039 (2024-01-01 to 2026-11-04) · 189 features

| Model | Train R²oos | Val R²oos | Test R²oos | Test direction hit | Test DM p | Overfit gap | Half-years beating RW |
|---|---|---|---|---|---|---|---|
| zero | +0.00% | +0.00% | **+0.00%** | – | – | +0.00% | 0/6 |
| mean | +0.47% | +8.10% | **+0.39%** | 0.527 | 0.933 | +0.96% | 4/6 |
| ridge | +6.24% | +2.12% | **-0.01%** | 0.527 | 0.998 | +6.45% | 4/6 |
| poly2 | +0.60% | +8.03% | **+0.41%** | 0.527 | 0.929 | +1.08% | 4/6 |
| xgboost | +6.04% | +8.42% | **+0.81%** | 0.527 | 0.862 | +5.70% | 4/6 |
| ridge_fixed | +85.63% | -800.17% | **-322.07%** | 0.546 | 0.000 | +402.86% | 0/6 |
| poly2_fixed | +66.30% | -67.55% | **-89.63%** | 0.423 | 0.000 | +149.98% | 0/6 |
| xgb_fixed | +95.39% | -134.67% | **-45.27%** | 0.567 | 0.036 | +138.72% | 2/6 |
| gru | +18.73% | +12.95% | **-68.40%** | 0.533 | 0.004 | +139.48% | 1/6 |
| gru_fixed | +98.79% | -213.13% | **-149.12%** | 0.541 | 0.000 | +247.88% | 0/6 |

Ranking on test with overfitting flags:

- **xgboost**: test R²oos +0.81%, DM p vs random walk 0.862, vs drift 0.451 · risk: large in-sample vs test gap, validation result did not hold on test
- **poly2**: test R²oos +0.41%, DM p vs random walk 0.929, vs drift 0.219 · risk: validation result did not hold on test
- **ridge**: test R²oos -0.01%, DM p vs random walk 0.998, vs drift 0.726 · risk: large in-sample vs test gap, no better than the constant-drift forecast
- **gru**: test R²oos -68.40%, DM p vs random walk 0.004, vs drift 0.005 · risk: large in-sample vs test gap, validation result did not hold on test, loses to random walk in most half-years, unstable across seeds, no better than the constant-drift forecast

**Verdict:** no model beats both the random walk and the constant drift significantly without an overfitting flag.

Overfitting probes (fixed settings, no validation brake): ridge_fixed in-sample +80.8% → test -322.1%; poly2_fixed in-sample +60.3% → test -89.6%; xgb_fixed in-sample +93.5% → test -45.3%; gru_fixed in-sample +98.8% → test -149.1%

GRU test R²oos by seed: -86.82%, -70.32%, -95.19%, -96.24%, -68.15%

## Walk-forward check (refit every 91 days, 2020 onwards)

Each quarter the models are re-tuned on the trailing year and refit on all earlier data, then forecast the next quarter. This tests the same models over about 25 different periods instead of one.

**Next 1 day return** · 25 folds, 2020-09-30 to 2026-12-03

| Model | R²oos | DM p vs random walk | DM p vs drift | 2020 | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 |
|---|---|---|---|---|---|---|---|---|---|---|
| zero | **+0.00%** | – | – | +0.0% | +0.0% | +0.0% | +0.0% | +0.0% | +0.0% | +0.0% |
| mean | **-0.12%** | 0.330 | – | +0.0% | -0.0% | -0.5% | +0.3% | +0.3% | -0.2% | -0.5% |
| ridge | **-0.58%** | 0.175 | 0.248 | -0.2% | -0.8% | -0.8% | -1.4% | +0.3% | -0.6% | -0.4% |
| poly2 | **-0.68%** | 0.237 | 0.290 | +0.1% | +0.4% | -2.1% | -1.8% | -0.1% | -0.0% | -1.8% |
| xgboost | **-0.54%** | 0.392 | 0.502 | -3.7% | +0.3% | -0.7% | -0.9% | -0.7% | -0.7% | -0.7% |

**Next 7 day return** · 25 folds, 2020-09-30 to 2026-11-27

| Model | R²oos | DM p vs random walk | DM p vs drift | 2020 | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 |
|---|---|---|---|---|---|---|---|---|---|---|
| zero | **+0.00%** | – | – | +0.0% | +0.0% | +0.0% | +0.0% | +0.0% | +0.0% | +0.0% |
| mean | **-0.75%** | 0.269 | – | +0.2% | -0.7% | -3.1% | +1.6% | +2.2% | -2.1% | -2.9% |
| ridge | **-2.29%** | 0.084 | 0.241 | +1.8% | -4.6% | -2.3% | -4.3% | +2.6% | -2.7% | -2.9% |
| poly2 | **-2.85%** | 0.264 | 0.376 | +2.6% | +1.9% | -5.8% | -17.0% | +0.7% | -1.9% | -4.4% |
| xgboost | **-8.24%** | 0.008 | 0.013 | +3.0% | -3.8% | -17.0% | -30.0% | +1.9% | -6.1% | -3.0% |

**Next 30 day return** · 25 folds, 2020-09-30 to 2026-11-04

| Model | R²oos | DM p vs random walk | DM p vs drift | 2020 | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 |
|---|---|---|---|---|---|---|---|---|---|---|
| zero | **+0.00%** | – | – | +0.0% | +0.0% | +0.0% | +0.0% | +0.0% | +0.0% | +0.0% |
| mean | **-2.59%** | 0.385 | – | +2.7% | -5.2% | -13.7% | +7.8% | +9.6% | -12.2% | -8.3% |
| ridge | **-15.24%** | 0.034 | 0.068 | +3.6% | -20.2% | -2.8% | -103.5% | +10.2% | -19.6% | -6.9% |
| poly2 | **-13.93%** | 0.030 | 0.041 | +2.7% | -6.1% | -57.8% | -26.7% | +7.1% | -15.6% | -10.4% |
| xgboost | **-23.56%** | 0.014 | 0.011 | -2.5% | -67.8% | -11.2% | -5.3% | +5.4% | -56.3% | -7.9% |

**Mean price over next 30 days (drives 50/100/200-day MA forecasts)** · 25 folds, 2020-09-30 to 2026-11-04

| Model | R²oos | DM p vs random walk | DM p vs drift | 2020 | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 |
|---|---|---|---|---|---|---|---|---|---|---|
| zero | **+0.00%** | – | – | +0.0% | +0.0% | +0.0% | +0.0% | +0.0% | +0.0% | +0.0% |
| mean | **-1.53%** | 0.592 | – | +4.6% | -3.4% | -14.1% | +8.7% | +8.8% | -10.5% | -8.1% |
| ridge | **-6.85%** | 0.184 | 0.230 | +5.9% | -16.8% | -0.5% | -28.9% | +8.9% | -15.4% | -6.8% |
| poly2 | **-8.88%** | 0.049 | 0.046 | +5.1% | -6.1% | -34.0% | -21.4% | +5.4% | -9.8% | -7.4% |
| xgboost | **-23.86%** | 0.028 | 0.022 | -1.8% | -50.1% | -10.6% | -60.1% | +6.3% | -37.5% | -8.7% |

## 50/100/200-day moving averages, 30 days ahead

Forecast = known part of the average + 30 predicted days (from the `m30` model). The naive forecast fills the 30 unknown days with today's price.

| Model | MA50 error | MA100 error | MA200 error | MA50 vs naive | MA100 vs naive | MA200 vs naive |
|---|---|---|---|---|---|---|
| gru | 4.90% | 2.50% | 1.29% | 1.322× | 1.316× | 1.305× |
| gru_fixed | 5.87% | 3.02% | 1.57% | 1.585× | 1.591× | 1.589× |
| mean | 3.76% | 1.92% | 1.00% | 1.016× | 1.013× | 1.014× |
| poly2 | 3.76% | 1.92% | 1.00% | 1.016× | 1.012× | 1.014× |
| poly2_fixed | 5.35% | 2.72% | 1.41% | 1.444× | 1.433× | 1.420× |
| ridge | 3.80% | 1.94% | 1.01% | 1.026× | 1.022× | 1.024× |
| ridge_fixed | 8.05% | 4.11% | 2.13% | 2.174× | 2.164× | 2.149× |
| xgb_fixed | 4.93% | 2.49% | 1.30% | 1.330× | 1.313× | 1.314× |
| xgboost | 3.76% | 1.92% | 1.00% | 1.015× | 1.011× | 1.012× |
| zero | 3.71% | 1.90% | 0.99% | 1.000× | 1.000× | 1.000× |

The naive forecast alone already explains MA50 96.0%, MA100 99.0%, MA200 99.8% of the variation in moving-average levels on test, so high R² on moving averages says nothing about skill.

## XGBoost: most used features (gain, final refit)

- `r1`: btc_ma_gap_20, fed_funds_chg_7, news_tone_conflict_lvl, btc_ma_gap_100, cm_exchange_supply_chg_7, ust10y_z365, ust10y_chg_30, gpr_acts_lvl, move_z365, ust10y_yahoo_z365, m2_chg_90, cm_issuance_chg_7
- `r7`: fin_conditions_z365, btc_mom_90, fin_conditions_lvl, fin_conditions_chg_30, ust2y_chg_30, ust10y_yahoo_lvl, epu_us_lvl
- `r30`: move_z365, fin_conditions_z365, ust10y_lvl, fed_funds_lvl, ust10y_yahoo_lvl, curve_10y2y_z365, ust10y_yahoo_z365, btc_ma_gap_100, breakeven5y_z365, usd_broad_gap_200, fed_balance_sheet_chg_90, btc_vol_90
- `m30`: ust10y_lvl, fed_balance_sheet_chg_90, fed_funds_lvl, fin_conditions_z365, m2_z365, ust10y_yahoo_lvl, fed_funds_z365, ust2y_chg_7, m2_chg_90, btc_mom_90, eth_ret_30, fin_conditions_lvl

## Data sources

| Series | Source | Kind | Lag (days) | From | To | Status |
|---|---|---|---|---|---|---|
| breakeven5y | FRED (St. Louis Fed) | level | 1 | 2010-01-04 | 2026-12-04 | ok |
| btc | Yahoo Finance | price | 0 | 2014-09-17 | 2026-12-05 | ok |
| btc_volume | Yahoo Finance | count | 0 | 2014-09-17 | 2026-12-05 | ok |
| cm_active_addresses | Coin Metrics community API | count | 1 | 2013-01-01 | 2026-12-04 | ok |
| cm_exchange_inflow | Coin Metrics community API | count | 1 | 2013-01-01 | 2026-12-04 | ok |
| cm_exchange_outflow | Coin Metrics community API | count | 1 | 2013-01-01 | 2026-12-04 | ok |
| cm_exchange_supply | Coin Metrics community API | count | 1 | 2013-01-01 | 2026-12-04 | ok |
| cm_hashrate | Coin Metrics community API | count | 1 | 2013-01-01 | 2026-12-04 | ok |
| cm_issuance | Coin Metrics community API | count | 1 | 2013-01-01 | 2026-12-04 | ok |
| cm_mvrv | Coin Metrics community API | level | 1 | 2013-01-01 | 2026-12-04 | ok |
| cm_price | Coin Metrics community API | price | 1 | 2013-01-01 | 2026-12-04 | ok |
| cm_tx_count | Coin Metrics community API | count | 1 | 2013-01-01 | 2026-12-04 | ok |
| coin | Yahoo Finance | price | 0 | 2021-04-14 | 2026-12-04 | ok |
| curve_10y2y | FRED (St. Louis Fed) | level | 1 | 2010-01-04 | 2026-12-04 | ok |
| dxy | Yahoo Finance | price | 0 | 2013-01-02 | 2026-12-04 | ok |
| emu_us | FRED (St. Louis Fed) | level | 1 | 2010-01-01 | 2026-12-03 | ok |
| epu_us | FRED (St. Louis Fed) | level | 1 | 2010-01-01 | 2026-12-03 | ok |
| eth | Yahoo Finance | price | 0 | 2017-11-09 | 2026-12-05 | ok |
| fear_greed | alternative.me | level | 0 | 2018-02-01 | 2026-12-05 | ok |
| fed_balance_sheet | FRED (St. Louis Fed) | count | 2 | 2010-01-06 | 2026-12-02 | ok |
| fed_funds | FRED (St. Louis Fed) | level | 1 | 2010-01-01 | 2026-12-03 | ok |
| fin_conditions | FRED (St. Louis Fed) | level | 7 | 2010-01-01 | 2026-11-27 | ok |
| funding_rate | Binance or BitMEX | | | | | failed: RuntimeError: binance: Binance HTTP 451; bitmex: BitMEX HTTP 403 |
| gold | Yahoo Finance | price | 0 | 2013-01-02 | 2026-12-04 | ok |
| gpr | Caldara & Iacoviello GPR | level | 1 | 2010-01-01 | 2026-12-01 | ok |
| gpr_acts | Caldara & Iacoviello GPR | level | 1 | 2010-01-01 | 2026-12-01 | ok |
| gpr_threats | Caldara & Iacoviello GPR | level | 1 | 2010-01-01 | 2026-12-01 | ok |
| hy_spread | FRED (St. Louis Fed) | level | 1 | 2023-12-05 | 2026-12-03 | ok |
| m2 | FRED (St. Louis Fed) | count | 60 | 2010-01-01 | 2026-10-01 | ok |
| move | Yahoo Finance | level | 0 | 2013-01-02 | 2026-12-04 | ok |
| mstr | Yahoo Finance | price | 0 | 2013-01-02 | 2026-12-04 | ok |
| nasdaq | Yahoo Finance | price | 0 | 2013-01-02 | 2026-12-04 | ok |
| news_tone_bitcoin | GDELT 2.0 DOC API | level | 1 | 2017-01-01 | 2026-12-04 | ok |
| news_tone_conflict | GDELT 2.0 DOC API | level | 1 | 2017-01-01 | 2026-12-04 | ok |
| news_tone_macro | GDELT 2.0 DOC API | level | 1 | 2017-01-01 | 2026-12-04 | ok |
| news_volume_bitcoin | GDELT 2.0 DOC API | count | 1 | 2017-01-01 | 2026-12-04 | ok |
| oil | Yahoo Finance | price | 0 | 2013-01-02 | 2026-12-04 | ok |
| reverse_repo | FRED (St. Louis Fed) | count | 1 | 2010-08-12 | 2026-12-04 | ok |
| sp500 | Yahoo Finance | price | 0 | 2013-01-02 | 2026-12-04 | ok |
| stablecoin_supply | DefiLlama | count | 1 | 2017-11-29 | 2026-12-05 | ok |
| treasury_account | FRED (St. Louis Fed) | count | 2 | 2010-01-06 | 2026-12-02 | ok |
| usd_broad | FRED (St. Louis Fed) | price | 1 | 2010-01-04 | 2026-11-27 | ok |
| ust10y | FRED (St. Louis Fed) | level | 1 | 2010-01-04 | 2026-12-03 | ok |
| ust10y_yahoo | Yahoo Finance | level | 0 | 2013-01-02 | 2026-12-04 | ok |
| ust2y | FRED (St. Louis Fed) | level | 1 | 2010-01-04 | 2026-12-03 | ok |
| vix | Yahoo Finance | level | 0 | 2013-01-02 | 2026-12-04 | ok |
| wiki_bitcoin | Wikimedia pageviews | count | 1 | 2015-07-01 | 2026-12-03 | ok |
| wiki_crypto | Wikimedia pageviews | count | 1 | 2015-07-01 | 2026-12-04 | ok |

Lag is the number of days a value is held back before the model may use it, so that only data that was public at the time enters each prediction.
