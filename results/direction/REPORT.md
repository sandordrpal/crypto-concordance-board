# Bitcoin model comparison: train, validate, test

Run: 2027-01-02 10:00 UTC · data collected 2027-01-02T09:31:40+00:00 · 44 of 48 series loaded · price base `btc` · runtime 21.4 min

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

Rows: train 1766, validation 365, test 1096 (2024-01-01 to 2026-12-31) · 177 features

| Model | Train R²oos | Val R²oos | Test R²oos | Test direction hit | Test DM p | Overfit gap | Half-years beating RW |
|---|---|---|---|---|---|---|---|
| zero | +0.00% | +0.00% | **+0.00%** | – | – | +0.00% | 0/6 |
| mean | +0.00% | +0.23% | **-0.05%** | 0.497 | 0.739 | +0.08% | 3/6 |
| ridge | +0.47% | -0.29% | **+0.02%** | 0.500 | 0.922 | +0.44% | 3/6 |
| poly2 | +0.01% | +0.22% | **-0.05%** | 0.497 | 0.747 | +0.08% | 3/6 |
| xgboost | +0.57% | +0.24% | **-0.05%** | 0.497 | 0.757 | +0.52% | 3/6 |
| ridge_fixed | +16.33% | -84.07% | **-156.52%** | 0.525 | 0.000 | +170.29% | 0/6 |
| poly2_fixed | +18.66% | -76.52% | **-25.30%** | 0.480 | 0.000 | +42.93% | 0/6 |
| xgb_fixed | +45.73% | -20.26% | **-3.21%** | 0.497 | 0.097 | +43.93% | 1/6 |
| gru | +2.41% | -1.97% | **-3.71%** | 0.499 | 0.002 | +7.14% | 0/6 |
| gru_fixed | +34.44% | -56.07% | **-54.35%** | 0.516 | 0.000 | +89.94% | 0/6 |

Ranking on test with overfitting flags:

- **ridge**: test R²oos +0.02%, DM p vs random walk 0.922, vs drift 0.525 · no risk flags
- **xgboost**: test R²oos -0.05%, DM p vs random walk 0.757, vs drift 0.981 · no risk flags
- **poly2**: test R²oos -0.05%, DM p vs random walk 0.747, vs drift 0.101 · no risk flags
- **gru**: test R²oos -3.71%, DM p vs random walk 0.002, vs drift 0.001 · risk: large in-sample vs test gap, loses to random walk in most half-years, no better than the constant-drift forecast

**Verdict:** no model beats both the random walk and the constant drift significantly without an overfitting flag.

Overfitting probes (fixed settings, no validation brake): ridge_fixed in-sample +13.8% → test -156.5%; poly2_fixed in-sample +17.6% → test -25.3%; xgb_fixed in-sample +40.7% → test -3.2%; gru_fixed in-sample +35.6% → test -54.4%

GRU test R²oos by seed: -5.15%, -3.36%, -3.37%, -4.04%, -4.69%

## Next 7 day return (`r7`, 7 d)

Rows: train 1760, validation 365, test 1090 (2024-01-01 to 2026-12-25) · 177 features

| Model | Train R²oos | Val R²oos | Test R²oos | Test direction hit | Test DM p | Overfit gap | Half-years beating RW |
|---|---|---|---|---|---|---|---|
| zero | +0.00% | +0.00% | **+0.00%** | – | – | +0.00% | 0/6 |
| mean | +0.03% | +1.24% | **-0.32%** | 0.505 | 0.730 | +0.53% | 3/6 |
| ridge | +2.30% | -1.25% | **-0.10%** | 0.504 | 0.931 | +2.34% | 3/6 |
| poly2 | +0.05% | +1.20% | **-0.31%** | 0.505 | 0.737 | +0.54% | 3/6 |
| xgboost | +0.44% | +1.16% | **-0.33%** | 0.505 | 0.739 | +0.89% | 2/6 |
| ridge_fixed | +53.62% | -96.91% | **-584.33%** | 0.529 | 0.000 | +632.53% | 0/6 |
| poly2_fixed | +42.97% | -73.00% | **-79.18%** | 0.431 | 0.000 | +118.23% | 0/6 |
| xgb_fixed | +80.41% | -109.83% | **-24.15%** | 0.495 | 0.000 | +99.56% | 0/6 |
| gru | +10.22% | +3.24% | **-34.05%** | 0.506 | 0.000 | +55.39% | 0/6 |
| gru_fixed | +91.23% | -169.63% | **-150.67%** | 0.467 | 0.000 | +241.80% | 0/6 |

Ranking on test with overfitting flags:

- **ridge**: test R²oos -0.10%, DM p vs random walk 0.931, vs drift 0.646 · no risk flags
- **poly2**: test R²oos -0.31%, DM p vs random walk 0.737, vs drift 0.048 · no risk flags
- **xgboost**: test R²oos -0.33%, DM p vs random walk 0.739, vs drift 0.905 · risk: loses to random walk in most half-years, no better than the constant-drift forecast
- **gru**: test R²oos -34.05%, DM p vs random walk 0.000, vs drift 0.000 · risk: large in-sample vs test gap, validation result did not hold on test, loses to random walk in most half-years, unstable across seeds, no better than the constant-drift forecast

**Verdict:** no model beats both the random walk and the constant drift significantly without an overfitting flag.

Overfitting probes (fixed settings, no validation brake): ridge_fixed in-sample +48.2% → test -584.3%; poly2_fixed in-sample +39.0% → test -79.2%; xgb_fixed in-sample +75.4% → test -24.1%; gru_fixed in-sample +91.1% → test -150.7%

GRU test R²oos by seed: -36.70%, -33.91%, -34.52%, -39.49%, -33.30%

## Next 30 day return (`r30`, 30 d)

Rows: train 1737, validation 365, test 1067 (2024-01-01 to 2026-12-02) · 177 features

| Model | Train R²oos | Val R²oos | Test R²oos | Test direction hit | Test DM p | Overfit gap | Half-years beating RW |
|---|---|---|---|---|---|---|---|
| zero | +0.00% | +0.00% | **+0.00%** | – | – | +0.00% | 0/6 |
| mean | +0.24% | +6.66% | **-1.60%** | 0.527 | 0.707 | +2.71% | 3/6 |
| ridge | +7.10% | -2.98% | **-1.89%** | 0.527 | 0.682 | +8.86% | 3/6 |
| poly2 | +0.65% | +6.64% | **-1.62%** | 0.527 | 0.704 | +3.16% | 3/6 |
| xgboost | +3.66% | +9.33% | **-1.36%** | 0.527 | 0.741 | +5.56% | 3/6 |
| ridge_fixed | +85.33% | -1399.27% | **-487.38%** | 0.491 | 0.000 | +567.24% | 0/6 |
| poly2_fixed | +67.89% | -142.78% | **-67.73%** | 0.440 | 0.000 | +128.81% | 0/6 |
| xgb_fixed | +95.40% | -156.39% | **-28.05%** | 0.591 | 0.072 | +122.11% | 1/6 |
| gru | +30.95% | +16.91% | **-67.32%** | 0.543 | 0.001 | +143.25% | 0/6 |
| gru_fixed | +97.47% | -25.27% | **-111.05%** | 0.545 | 0.000 | +208.42% | 0/6 |

Ranking on test with overfitting flags:

- **xgboost**: test R²oos -1.36%, DM p vs random walk 0.741, vs drift 0.216 · risk: large in-sample vs test gap, validation result did not hold on test
- **poly2**: test R²oos -1.62%, DM p vs random walk 0.704, vs drift 0.575 · risk: validation result did not hold on test, no better than the constant-drift forecast
- **ridge**: test R²oos -1.89%, DM p vs random walk 0.682, vs drift 0.785 · risk: large in-sample vs test gap, no better than the constant-drift forecast
- **gru**: test R²oos -67.32%, DM p vs random walk 0.001, vs drift 0.001 · risk: large in-sample vs test gap, validation result did not hold on test, loses to random walk in most half-years, unstable across seeds, no better than the constant-drift forecast

**Verdict:** no model beats both the random walk and the constant drift significantly without an overfitting flag.

Overfitting probes (fixed settings, no validation brake): ridge_fixed in-sample +79.9% → test -487.4%; poly2_fixed in-sample +61.1% → test -67.7%; xgb_fixed in-sample +94.1% → test -28.1%; gru_fixed in-sample +97.4% → test -111.0%

GRU test R²oos by seed: -79.61%, -70.27%, -89.69%, -79.24%, -65.49%

## Mean price over next 30 days (drives 50/100/200-day MA forecasts) (`m30`, 30 d)

Rows: train 1737, validation 365, test 1067 (2024-01-01 to 2026-12-02) · 177 features

| Model | Train R²oos | Val R²oos | Test R²oos | Test direction hit | Test DM p | Overfit gap | Half-years beating RW |
|---|---|---|---|---|---|---|---|
| zero | +0.00% | +0.00% | **+0.00%** | – | – | +0.00% | 0/6 |
| mean | +0.47% | +8.10% | **-1.67%** | 0.514 | 0.709 | +3.02% | 3/6 |
| ridge | +5.99% | +1.73% | **-1.88%** | 0.514 | 0.697 | +8.03% | 3/6 |
| poly2 | +0.85% | +8.05% | **-1.68%** | 0.514 | 0.708 | +3.43% | 3/6 |
| xgboost | +1.45% | +8.23% | **-1.50%** | 0.514 | 0.735 | +3.61% | 3/6 |
| ridge_fixed | +84.43% | -706.69% | **-374.90%** | 0.540 | 0.000 | +454.23% | 0/6 |
| poly2_fixed | +64.25% | -79.96% | **-80.30%** | 0.427 | 0.000 | +138.34% | 0/6 |
| xgb_fixed | +95.26% | -196.67% | **-47.24%** | 0.545 | 0.013 | +140.82% | 2/6 |
| gru | +21.80% | +18.02% | **-71.62%** | 0.481 | 0.000 | +137.28% | 0/6 |
| gru_fixed | +98.67% | -85.02% | **-159.51%** | 0.477 | 0.000 | +258.21% | 0/6 |

Ranking on test with overfitting flags:

- **xgboost**: test R²oos -1.50%, DM p vs random walk 0.735, vs drift 0.419 · risk: validation result did not hold on test
- **poly2**: test R²oos -1.68%, DM p vs random walk 0.708, vs drift 0.740 · risk: validation result did not hold on test, no better than the constant-drift forecast
- **ridge**: test R²oos -1.88%, DM p vs random walk 0.697, vs drift 0.841 · risk: large in-sample vs test gap, no better than the constant-drift forecast
- **gru**: test R²oos -71.62%, DM p vs random walk 0.000, vs drift 0.000 · risk: large in-sample vs test gap, validation result did not hold on test, loses to random walk in most half-years, unstable across seeds, no better than the constant-drift forecast

**Verdict:** no model beats both the random walk and the constant drift significantly without an overfitting flag.

Overfitting probes (fixed settings, no validation brake): ridge_fixed in-sample +79.3% → test -374.9%; poly2_fixed in-sample +58.0% → test -80.3%; xgb_fixed in-sample +93.6% → test -47.2%; gru_fixed in-sample +98.7% → test -159.5%

GRU test R²oos by seed: -75.32%, -79.48%, -99.16%, -96.29%, -49.23%

## Walk-forward check (refit every 91 days, 2020 onwards)

Each quarter the models are re-tuned on the trailing year and refit on all earlier data, then forecast the next quarter. This tests the same models over about 25 different periods instead of one.

**Next 1 day return** · 26 folds, 2020-09-30 to 2026-12-31

| Model | R²oos | DM p vs random walk | DM p vs drift | 2020 | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 |
|---|---|---|---|---|---|---|---|---|---|---|
| zero | **+0.00%** | – | – | +0.0% | +0.0% | +0.0% | +0.0% | +0.0% | +0.0% | +0.0% |
| mean | **-0.11%** | 0.341 | – | +0.0% | -0.0% | -0.5% | +0.3% | +0.3% | -0.2% | -0.4% |
| ridge | **-0.65%** | 0.134 | 0.193 | +0.6% | -0.7% | -1.4% | -1.4% | +0.3% | -0.5% | -0.3% |
| poly2 | **-0.49%** | 0.356 | 0.452 | +0.2% | +0.9% | -2.6% | -0.7% | -0.2% | -0.5% | -1.2% |
| xgboost | **-0.32%** | 0.505 | 0.652 | -2.8% | +0.5% | +0.2% | -1.0% | -0.3% | -1.9% | -0.7% |

**Next 7 day return** · 26 folds, 2020-09-30 to 2026-12-25

| Model | R²oos | DM p vs random walk | DM p vs drift | 2020 | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 |
|---|---|---|---|---|---|---|---|---|---|---|
| zero | **+0.00%** | – | – | +0.0% | +0.0% | +0.0% | +0.0% | +0.0% | +0.0% | +0.0% |
| mean | **-0.80%** | 0.234 | – | +0.2% | -0.7% | -3.1% | +1.6% | +2.2% | -2.1% | -2.7% |
| ridge | **-2.51%** | 0.057 | 0.193 | +1.9% | -4.8% | -2.9% | -4.5% | +2.7% | -3.7% | -2.6% |
| poly2 | **-6.24%** | 0.007 | 0.018 | +7.8% | -2.2% | -12.3% | -22.8% | -5.3% | -1.9% | -3.5% |
| xgboost | **-7.90%** | 0.010 | 0.019 | +2.9% | -2.5% | -13.8% | -36.8% | +2.1% | -6.6% | -3.0% |

**Next 30 day return** · 25 folds, 2020-09-30 to 2026-12-02

| Model | R²oos | DM p vs random walk | DM p vs drift | 2020 | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 |
|---|---|---|---|---|---|---|---|---|---|---|
| zero | **+0.00%** | – | – | +0.0% | +0.0% | +0.0% | +0.0% | +0.0% | +0.0% | +0.0% |
| mean | **-2.99%** | 0.303 | – | +2.7% | -5.2% | -13.7% | +7.8% | +9.6% | -12.2% | -9.4% |
| ridge | **-15.98%** | 0.018 | 0.043 | +3.8% | -19.1% | -14.6% | -93.7% | +10.5% | -25.7% | -8.1% |
| poly2 | **-24.30%** | 0.002 | 0.003 | +2.8% | -27.3% | -86.9% | -31.0% | +6.6% | -13.1% | -13.4% |
| xgboost | **-23.57%** | 0.015 | 0.014 | +1.2% | -67.0% | -11.7% | -12.9% | -4.6% | -42.5% | -9.3% |

**Mean price over next 30 days (drives 50/100/200-day MA forecasts)** · 25 folds, 2020-09-30 to 2026-12-02

| Model | R²oos | DM p vs random walk | DM p vs drift | 2020 | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 |
|---|---|---|---|---|---|---|---|---|---|---|
| zero | **+0.00%** | – | – | +0.0% | +0.0% | +0.0% | +0.0% | +0.0% | +0.0% | +0.0% |
| mean | **-2.05%** | 0.462 | – | +4.6% | -3.4% | -14.1% | +8.7% | +8.8% | -10.5% | -9.9% |
| ridge | **-6.88%** | 0.129 | 0.176 | +6.0% | -18.5% | -4.1% | -14.7% | +9.3% | -21.8% | -8.7% |
| poly2 | **-17.48%** | 0.005 | 0.006 | +5.0% | -26.7% | -46.1% | -27.3% | +5.0% | -11.0% | -13.6% |
| xgboost | **-18.33%** | 0.030 | 0.028 | +5.3% | -38.9% | -11.7% | -50.2% | +7.7% | -38.7% | -10.1% |

## 50/100/200-day moving averages, 30 days ahead

Forecast = known part of the average + 30 predicted days (from the `m30` model). The naive forecast fills the 30 unknown days with today's price.

| Model | MA50 error | MA100 error | MA200 error | MA50 vs naive | MA100 vs naive | MA200 vs naive |
|---|---|---|---|---|---|---|
| gru | 5.27% | 2.66% | 1.39% | 1.348× | 1.344× | 1.345× |
| gru_fixed | 6.52% | 3.32% | 1.74% | 1.670× | 1.681× | 1.686× |
| mean | 3.99% | 2.01% | 1.05% | 1.021× | 1.017× | 1.018× |
| poly2 | 3.99% | 2.01% | 1.05% | 1.021× | 1.017× | 1.018× |
| poly2_fixed | 5.47% | 2.75% | 1.43% | 1.400× | 1.391× | 1.390× |
| ridge | 4.02% | 2.03% | 1.06% | 1.029× | 1.025× | 1.027× |
| ridge_fixed | 8.72% | 4.42% | 2.30% | 2.233× | 2.240× | 2.232× |
| xgb_fixed | 5.21% | 2.60% | 1.35% | 1.333× | 1.314× | 1.313× |
| xgboost | 3.99% | 2.01% | 1.05% | 1.021× | 1.017× | 1.018× |
| zero | 3.91% | 1.98% | 1.03% | 1.000× | 1.000× | 1.000× |

The naive forecast alone already explains MA50 95.8%, MA100 98.9%, MA200 99.8% of the variation in moving-average levels on test, so high R² on moving averages says nothing about skill.

## XGBoost: most used features (gain, final refit)

- `r1`: cm_exchange_supply_chg_90, reverse_repo_chg_30, fin_conditions_chg_7, treasury_account_chg_90, btc_mom_365, news_tone_bitcoin_chg_30, btc_ma_gap_50, reverse_repo_z365, wiki_bitcoin_z365, gpr_threats_chg_30, breakeven5y_lvl, btc_mom_90
- `r7`: fin_conditions_z365, btc_mom_90, epu_us_lvl
- `r30`: ust10y_yahoo_lvl, ust10y_lvl, fed_funds_lvl, fed_balance_sheet_chg_90, fed_funds_z365, stablecoin_supply_chg_30, mstr_gap_200, fin_conditions_lvl, btc_mom_60, btc_vol_90, m2_chg_30, btc_mom_365
- `m30`: fin_conditions_z365, ust10y_yahoo_lvl, btc_ma_gap_100

## Data sources

| Series | Source | Kind | Lag (days) | From | To | Status |
|---|---|---|---|---|---|---|
| breakeven5y | FRED (St. Louis Fed) | level | 1 | 2010-01-04 | 2026-12-31 | ok |
| btc | Yahoo Finance | price | 0 | 2014-09-17 | 2027-01-02 | ok |
| btc_volume | Yahoo Finance | count | 0 | 2014-09-17 | 2027-01-02 | ok |
| cm_active_addresses | Coin Metrics community API | count | 1 | 2013-01-01 | 2027-01-01 | ok |
| cm_exchange_inflow | Coin Metrics community API | count | 1 | 2013-01-01 | 2027-01-01 | ok |
| cm_exchange_outflow | Coin Metrics community API | count | 1 | 2013-01-01 | 2027-01-01 | ok |
| cm_exchange_supply | Coin Metrics community API | count | 1 | 2013-01-01 | 2027-01-01 | ok |
| cm_hashrate | Coin Metrics community API | count | 1 | 2013-01-01 | 2027-01-01 | ok |
| cm_issuance | Coin Metrics community API | count | 1 | 2013-01-01 | 2027-01-01 | ok |
| cm_mvrv | Coin Metrics community API | level | 1 | 2013-01-01 | 2027-01-01 | ok |
| cm_price | Coin Metrics community API | price | 1 | 2013-01-01 | 2027-01-01 | ok |
| cm_tx_count | Coin Metrics community API | count | 1 | 2013-01-01 | 2027-01-01 | ok |
| coin | Yahoo Finance | price | 0 | 2021-04-14 | 2026-12-31 | ok |
| curve_10y2y | FRED (St. Louis Fed) | level | 1 | 2010-01-04 | 2026-12-31 | ok |
| dxy | Yahoo Finance | price | 0 | 2013-01-02 | 2026-12-31 | ok |
| emu_us | FRED (St. Louis Fed) | level | 1 | 2010-01-01 | 2026-12-31 | ok |
| epu_us | FRED (St. Louis Fed) | level | 1 | 2010-01-01 | 2026-12-31 | ok |
| eth | Yahoo Finance | price | 0 | 2017-11-09 | 2027-01-02 | ok |
| fear_greed | alternative.me | level | 0 | 2018-02-01 | 2027-01-02 | ok |
| fed_balance_sheet | FRED (St. Louis Fed) | count | 2 | 2010-01-06 | 2026-12-30 | ok |
| fed_funds | FRED (St. Louis Fed) | level | 1 | 2010-01-01 | 2026-12-30 | ok |
| fin_conditions | FRED (St. Louis Fed) | level | 7 | 2010-01-01 | 2026-12-25 | ok |
| funding_rate | Binance or BitMEX | | | | | failed: RuntimeError: binance: Binance HTTP 451; bitmex: BitMEX HTTP 403 |
| gold | Yahoo Finance | price | 0 | 2013-01-02 | 2026-12-31 | ok |
| gpr | Caldara & Iacoviello GPR | level | 1 | 2010-01-01 | 2026-12-28 | ok |
| gpr_acts | Caldara & Iacoviello GPR | level | 1 | 2010-01-01 | 2026-12-28 | ok |
| gpr_threats | Caldara & Iacoviello GPR | level | 1 | 2010-01-01 | 2026-12-28 | ok |
| hy_spread | FRED (St. Louis Fed) | level | 1 | 2024-01-02 | 2026-12-30 | ok |
| m2 | FRED (St. Louis Fed) | count | 60 | 2010-01-01 | 2026-11-01 | ok |
| move | Yahoo Finance | level | 0 | 2013-01-02 | 2026-12-31 | ok |
| mstr | Yahoo Finance | price | 0 | 2013-01-02 | 2026-12-31 | ok |
| nasdaq | Yahoo Finance | price | 0 | 2013-01-02 | 2026-12-31 | ok |
| news_tone_bitcoin | GDELT 2.0 DOC API | level | 1 | 2017-01-01 | 2027-01-02 | ok |
| news_tone_conflict | GDELT | | | | | failed: RuntimeError: GDELT rate limit persisted |
| news_tone_macro | GDELT | | | | | failed: RuntimeError: GDELT rate limit persisted |
| news_volume_bitcoin | GDELT | | | | | failed: RuntimeError: GDELT rate limit persisted |
| oil | Yahoo Finance | price | 0 | 2013-01-02 | 2026-12-31 | ok |
| reverse_repo | FRED (St. Louis Fed) | count | 1 | 2010-08-12 | 2026-12-31 | ok |
| sp500 | Yahoo Finance | price | 0 | 2013-01-02 | 2026-12-31 | ok |
| stablecoin_supply | DefiLlama | count | 1 | 2017-11-29 | 2027-01-02 | ok |
| treasury_account | FRED (St. Louis Fed) | count | 2 | 2010-01-06 | 2026-12-30 | ok |
| usd_broad | FRED (St. Louis Fed) | price | 1 | 2010-01-04 | 2026-12-24 | ok |
| ust10y | FRED (St. Louis Fed) | level | 1 | 2010-01-04 | 2026-12-30 | ok |
| ust10y_yahoo | Yahoo Finance | level | 0 | 2013-01-02 | 2026-12-31 | ok |
| ust2y | FRED (St. Louis Fed) | level | 1 | 2010-01-04 | 2026-12-30 | ok |
| vix | Yahoo Finance | level | 0 | 2013-01-02 | 2026-12-31 | ok |
| wiki_bitcoin | Wikimedia pageviews | count | 1 | 2015-07-01 | 2026-12-31 | ok |
| wiki_crypto | Wikimedia pageviews | count | 1 | 2015-07-01 | 2026-12-31 | ok |

Lag is the number of days a value is held back before the model may use it, so that only data that was public at the time enters each prediction.
