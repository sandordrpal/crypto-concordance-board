# Bitcoin model comparison: train, validate, test

Run: 2026-12-19 08:40 UTC · data collected 2026-12-19T08:13:59+00:00 · 37 of 48 series loaded · price base `btc` · runtime 19.6 min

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

Rows: train 1766, validation 365, test 1082 (2024-01-01 to 2026-12-17) · 149 features

| Model | Train R²oos | Val R²oos | Test R²oos | Test direction hit | Test DM p | Overfit gap | Half-years beating RW |
|---|---|---|---|---|---|---|---|
| zero | +0.00% | +0.00% | **+0.00%** | – | – | +0.00% | 0/6 |
| mean | +0.00% | +0.23% | **-0.06%** | 0.499 | 0.710 | +0.09% | 3/6 |
| ridge | +0.41% | -0.10% | **+0.02%** | 0.508 | 0.918 | +0.39% | 4/6 |
| poly2 | +9.83% | +1.95% | **-0.60%** | 0.502 | 0.669 | +10.42% | 2/6 |
| xgboost | +1.68% | +0.28% | **-0.10%** | 0.513 | 0.649 | +1.86% | 3/6 |
| ridge_fixed | +13.83% | -104.34% | **-85.93%** | 0.511 | 0.000 | +97.57% | 0/6 |
| poly2_fixed | +20.61% | -30.41% | **-23.85%** | 0.508 | 0.000 | +42.32% | 0/6 |
| xgb_fixed | +45.79% | -12.52% | **-3.61%** | 0.506 | 0.062 | +44.49% | 1/6 |
| gru | +2.88% | -3.15% | **-3.02%** | 0.503 | 0.003 | +6.87% | 0/6 |
| gru_fixed | +35.75% | -73.05% | **-55.83%** | 0.506 | 0.000 | +93.81% | 0/6 |

Ranking on test with overfitting flags:

- **ridge**: test R²oos +0.02%, DM p vs random walk 0.918, vs drift 0.503 · no risk flags
- **xgboost**: test R²oos -0.10%, DM p vs random walk 0.649, vs drift 0.775 · risk: no better than the constant-drift forecast
- **poly2**: test R²oos -0.60%, DM p vs random walk 0.669, vs drift 0.699 · risk: large in-sample vs test gap, loses to random walk in most half-years, no better than the constant-drift forecast
- **gru**: test R²oos -3.02%, DM p vs random walk 0.003, vs drift 0.003 · risk: large in-sample vs test gap, loses to random walk in most half-years, no better than the constant-drift forecast

**Verdict:** no model beats both the random walk and the constant drift significantly without an overfitting flag.

Overfitting probes (fixed settings, no validation brake): ridge_fixed in-sample +11.6% → test -85.9%; poly2_fixed in-sample +18.5% → test -23.8%; xgb_fixed in-sample +40.9% → test -3.6%; gru_fixed in-sample +38.0% → test -55.8%

GRU test R²oos by seed: -3.29%, -4.79%, -2.09%, -3.92%, -3.63%

## Next 7 day return (`r7`, 7 d)

Rows: train 1760, validation 365, test 1076 (2024-01-01 to 2026-12-11) · 149 features

| Model | Train R²oos | Val R²oos | Test R²oos | Test direction hit | Test DM p | Overfit gap | Half-years beating RW |
|---|---|---|---|---|---|---|---|
| zero | +0.00% | +0.00% | **+0.00%** | – | – | +0.00% | 0/6 |
| mean | +0.03% | +1.24% | **-0.40%** | 0.502 | 0.661 | +0.62% | 3/6 |
| ridge | +1.89% | -0.39% | **-0.22%** | 0.505 | 0.833 | +2.10% | 2/6 |
| poly2 | +15.38% | +2.46% | **-3.68%** | 0.494 | 0.020 | +19.43% | 1/6 |
| xgboost | +1.86% | +1.24% | **-0.44%** | 0.502 | 0.646 | +2.28% | 3/6 |
| ridge_fixed | +44.17% | -379.84% | **-234.45%** | 0.495 | 0.000 | +272.35% | 0/6 |
| poly2_fixed | +48.52% | -67.12% | **-63.02%** | 0.489 | 0.000 | +108.19% | 0/6 |
| xgb_fixed | +78.52% | -165.48% | **-21.41%** | 0.484 | 0.000 | +95.29% | 0/6 |
| gru | +8.41% | -3.41% | **-29.11%** | 0.451 | 0.000 | +55.07% | 0/6 |
| gru_fixed | +91.33% | -167.60% | **-138.19%** | 0.515 | 0.000 | +229.75% | 0/6 |

Ranking on test with overfitting flags:

- **ridge**: test R²oos -0.22%, DM p vs random walk 0.833, vs drift 0.696 · risk: loses to random walk in most half-years
- **xgboost**: test R²oos -0.44%, DM p vs random walk 0.646, vs drift 0.737 · risk: no better than the constant-drift forecast
- **poly2**: test R²oos -3.68%, DM p vs random walk 0.020, vs drift 0.012 · risk: large in-sample vs test gap, validation result did not hold on test, loses to random walk in most half-years, no better than the constant-drift forecast
- **gru**: test R²oos -29.11%, DM p vs random walk 0.000, vs drift 0.000 · risk: large in-sample vs test gap, validation result did not hold on test, loses to random walk in most half-years, unstable across seeds, no better than the constant-drift forecast

**Verdict:** no model beats both the random walk and the constant drift significantly without an overfitting flag.

Overfitting probes (fixed settings, no validation brake): ridge_fixed in-sample +37.9% → test -234.5%; poly2_fixed in-sample +45.2% → test -63.0%; xgb_fixed in-sample +73.9% → test -21.4%; gru_fixed in-sample +91.6% → test -138.2%

GRU test R²oos by seed: -34.96%, -35.99%, -26.12%, -27.93%, -29.99%

## Next 30 day return (`r30`, 30 d)

Rows: train 1737, validation 365, test 1053 (2024-01-01 to 2026-11-18) · 149 features

| Model | Train R²oos | Val R²oos | Test R²oos | Test direction hit | Test DM p | Overfit gap | Half-years beating RW |
|---|---|---|---|---|---|---|---|
| zero | +0.00% | +0.00% | **+0.00%** | – | – | +0.00% | 0/6 |
| mean | +0.24% | +6.66% | **-1.04%** | 0.534 | 0.806 | +2.16% | 3/6 |
| ridge | +6.10% | +0.47% | **-0.70%** | 0.534 | 0.873 | +6.86% | 3/6 |
| poly2 | +10.20% | +7.56% | **-1.89%** | 0.528 | 0.677 | +13.24% | 3/6 |
| xgboost | +7.52% | +10.55% | **-1.85%** | 0.534 | 0.696 | +9.60% | 3/6 |
| ridge_fixed | +80.85% | -1485.63% | **-205.80%** | 0.525 | 0.000 | +280.96% | 0/6 |
| poly2_fixed | +68.36% | -316.92% | **-62.13%** | 0.419 | 0.000 | +124.44% | 0/6 |
| xgb_fixed | +95.02% | -185.57% | **-30.76%** | 0.576 | 0.028 | +124.11% | 1/6 |
| gru | +26.15% | -15.86% | **-49.38%** | 0.546 | 0.002 | +126.74% | 0/6 |
| gru_fixed | +97.51% | -124.44% | **-84.38%** | 0.538 | 0.000 | +181.85% | 0/6 |

Ranking on test with overfitting flags:

- **ridge**: test R²oos -0.70%, DM p vs random walk 0.873, vs drift 0.763 · risk: large in-sample vs test gap
- **xgboost**: test R²oos -1.85%, DM p vs random walk 0.696, vs drift 0.177 · risk: large in-sample vs test gap, validation result did not hold on test, no better than the constant-drift forecast
- **poly2**: test R²oos -1.89%, DM p vs random walk 0.677, vs drift 0.362 · risk: large in-sample vs test gap, validation result did not hold on test, no better than the constant-drift forecast
- **gru**: test R²oos -49.38%, DM p vs random walk 0.002, vs drift 0.008 · risk: large in-sample vs test gap, validation result did not hold on test, loses to random walk in most half-years, unstable across seeds, no better than the constant-drift forecast

**Verdict:** no model beats both the random walk and the constant drift significantly without an overfitting flag.

Overfitting probes (fixed settings, no validation brake): ridge_fixed in-sample +75.2% → test -205.8%; poly2_fixed in-sample +62.3% → test -62.1%; xgb_fixed in-sample +93.3% → test -30.8%; gru_fixed in-sample +97.5% → test -84.4%

GRU test R²oos by seed: -69.72%, -46.41%, -51.90%, -63.40%, -58.36%

## Mean price over next 30 days (drives 50/100/200-day MA forecasts) (`m30`, 30 d)

Rows: train 1737, validation 365, test 1053 (2024-01-01 to 2026-11-18) · 149 features

| Model | Train R²oos | Val R²oos | Test R²oos | Test direction hit | Test DM p | Overfit gap | Half-years beating RW |
|---|---|---|---|---|---|---|---|
| zero | +0.00% | +0.00% | **+0.00%** | – | – | +0.00% | 0/6 |
| mean | +0.47% | +8.10% | **-0.75%** | 0.520 | 0.870 | +2.10% | 3/6 |
| ridge | +5.14% | +4.05% | **-0.70%** | 0.520 | 0.882 | +6.16% | 3/6 |
| poly2 | +20.59% | +11.81% | **-4.73%** | 0.513 | 0.343 | +26.44% | 3/6 |
| xgboost | +6.42% | +9.49% | **-1.23%** | 0.520 | 0.801 | +7.16% | 3/6 |
| ridge_fixed | +76.85% | -1105.87% | **-133.97%** | 0.523 | 0.000 | +204.63% | 0/6 |
| poly2_fixed | +65.44% | -188.22% | **-69.71%** | 0.438 | 0.000 | +130.06% | 0/6 |
| xgb_fixed | +94.28% | -212.13% | **-27.61%** | 0.542 | 0.033 | +119.92% | 1/6 |
| gru | +23.87% | -5.81% | **-64.69%** | 0.509 | 0.000 | +135.91% | 0/6 |
| gru_fixed | +98.80% | -167.80% | **-131.95%** | 0.504 | 0.000 | +230.75% | 0/6 |

Ranking on test with overfitting flags:

- **ridge**: test R²oos -0.70%, DM p vs random walk 0.882, vs drift 0.963 · risk: large in-sample vs test gap
- **xgboost**: test R²oos -1.23%, DM p vs random walk 0.801, vs drift 0.310 · risk: large in-sample vs test gap, validation result did not hold on test, no better than the constant-drift forecast
- **poly2**: test R²oos -4.73%, DM p vs random walk 0.343, vs drift 0.061 · risk: large in-sample vs test gap, validation result did not hold on test, no better than the constant-drift forecast
- **gru**: test R²oos -64.69%, DM p vs random walk 0.000, vs drift 0.002 · risk: large in-sample vs test gap, validation result did not hold on test, loses to random walk in most half-years, unstable across seeds, no better than the constant-drift forecast

**Verdict:** no model beats both the random walk and the constant drift significantly without an overfitting flag.

Overfitting probes (fixed settings, no validation brake): ridge_fixed in-sample +70.7% → test -134.0%; poly2_fixed in-sample +60.3% → test -69.7%; xgb_fixed in-sample +92.3% → test -27.6%; gru_fixed in-sample +98.8% → test -131.9%

GRU test R²oos by seed: -83.85%, -57.80%, -74.21%, -72.90%, -70.08%

## Walk-forward check (refit every 91 days, 2020 onwards)

Each quarter the models are re-tuned on the trailing year and refit on all earlier data, then forecast the next quarter. This tests the same models over about 25 different periods instead of one.

**Next 1 day return** · 25 folds, 2020-09-30 to 2026-12-17

| Model | R²oos | DM p vs random walk | DM p vs drift | 2020 | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 |
|---|---|---|---|---|---|---|---|---|---|---|
| zero | **+0.00%** | – | – | +0.0% | +0.0% | +0.0% | +0.0% | +0.0% | +0.0% | +0.0% |
| mean | **-0.11%** | 0.333 | – | +0.0% | -0.0% | -0.5% | +0.3% | +0.3% | -0.2% | -0.5% |
| ridge | **-0.48%** | 0.282 | 0.395 | +0.6% | -0.6% | -0.9% | -1.2% | +0.3% | -0.3% | -0.2% |
| poly2 | **-0.25%** | 0.748 | 0.856 | +1.5% | -0.8% | -0.8% | +0.5% | +0.0% | +0.0% | +0.5% |
| xgboost | **-0.34%** | 0.520 | 0.655 | +2.3% | -0.7% | -0.5% | -0.1% | +0.0% | -0.6% | -0.8% |

**Next 7 day return** · 25 folds, 2020-09-30 to 2026-12-11

| Model | R²oos | DM p vs random walk | DM p vs drift | 2020 | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 |
|---|---|---|---|---|---|---|---|---|---|---|
| zero | **+0.00%** | – | – | +0.0% | +0.0% | +0.0% | +0.0% | +0.0% | +0.0% | +0.0% |
| mean | **-0.83%** | 0.218 | – | +0.2% | -0.7% | -3.1% | +1.6% | +2.2% | -2.1% | -3.0% |
| ridge | **-2.05%** | 0.075 | 0.273 | +1.8% | -4.1% | -1.8% | -4.6% | +2.1% | -3.4% | -1.9% |
| poly2 | **-2.89%** | 0.297 | 0.416 | +6.7% | -0.5% | -10.9% | -7.6% | +1.1% | -0.9% | -3.0% |
| xgboost | **-3.48%** | 0.112 | 0.177 | +2.4% | -0.2% | -1.2% | -24.3% | -0.3% | -3.2% | -2.9% |

**Next 30 day return** · 25 folds, 2020-09-30 to 2026-11-18

| Model | R²oos | DM p vs random walk | DM p vs drift | 2020 | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 |
|---|---|---|---|---|---|---|---|---|---|---|
| zero | **+0.00%** | – | – | +0.0% | +0.0% | +0.0% | +0.0% | +0.0% | +0.0% | +0.0% |
| mean | **-2.84%** | 0.330 | – | +2.7% | -5.2% | -13.7% | +7.8% | +9.6% | -12.2% | -8.7% |
| ridge | **-5.64%** | 0.259 | 0.501 | +4.0% | -11.7% | -5.2% | -22.3% | +9.9% | -18.1% | -6.5% |
| poly2 | **-14.12%** | 0.049 | 0.093 | +3.0% | -17.3% | -48.8% | -18.0% | +7.3% | -14.8% | -9.0% |
| xgboost | **-18.64%** | 0.003 | 0.005 | -0.5% | -60.0% | -10.0% | -1.5% | +9.5% | -34.2% | -8.8% |

**Mean price over next 30 days (drives 50/100/200-day MA forecasts)** · 25 folds, 2020-09-30 to 2026-11-18

| Model | R²oos | DM p vs random walk | DM p vs drift | 2020 | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 |
|---|---|---|---|---|---|---|---|---|---|---|
| zero | **+0.00%** | – | – | +0.0% | +0.0% | +0.0% | +0.0% | +0.0% | +0.0% | +0.0% |
| mean | **-1.80%** | 0.522 | – | +4.6% | -3.4% | -14.1% | +8.7% | +8.8% | -10.5% | -9.2% |
| ridge | **-4.36%** | 0.281 | 0.385 | +6.1% | -13.9% | -3.4% | -7.7% | +8.4% | -15.0% | -7.0% |
| poly2 | **-12.33%** | 0.068 | 0.054 | +5.4% | -33.3% | -18.9% | -11.2% | +7.0% | -10.7% | -7.5% |
| xgboost | **-12.39%** | 0.040 | 0.022 | +6.0% | -41.9% | -7.1% | -1.2% | +8.2% | -25.0% | -9.2% |

## 50/100/200-day moving averages, 30 days ahead

Forecast = known part of the average + 30 predicted days (from the `m30` model). The naive forecast fills the 30 unknown days with today's price.

| Model | MA50 error | MA100 error | MA200 error | MA50 vs naive | MA100 vs naive | MA200 vs naive |
|---|---|---|---|---|---|---|
| gru | 5.03% | 2.57% | 1.34% | 1.318× | 1.321× | 1.323× |
| gru_fixed | 6.19% | 3.17% | 1.65% | 1.623× | 1.632× | 1.629× |
| mean | 3.88% | 1.97% | 1.03% | 1.019× | 1.015× | 1.016× |
| poly2 | 3.99% | 2.02% | 1.06% | 1.047× | 1.042× | 1.042× |
| poly2_fixed | 5.12% | 2.61% | 1.36% | 1.343× | 1.342× | 1.336× |
| ridge | 3.91% | 1.99% | 1.04% | 1.027× | 1.023× | 1.025× |
| ridge_fixed | 6.37% | 3.24% | 1.69% | 1.670× | 1.669× | 1.662× |
| xgb_fixed | 4.82% | 2.44% | 1.27% | 1.265× | 1.256× | 1.249× |
| xgboost | 3.90% | 1.98% | 1.03% | 1.023× | 1.019× | 1.020× |
| zero | 3.81% | 1.94% | 1.01% | 1.000× | 1.000× | 1.000× |

The naive forecast alone already explains MA50 95.8%, MA100 99.0%, MA200 99.8% of the variation in moving-average levels on test, so high R² on moving averages says nothing about skill.

## XGBoost: most used features (gain, final refit)

- `r1`: btc_mom_60, sp500_ret_7, btc_mom_90, cm_exchange_supply_chg_7, cm_exchange_supply_z365, wiki_bitcoin_z365, stablecoin_supply_z365, btc_mom_365, news_tone_bitcoin_chg_30, fed_funds_z365, fear_greed_lvl, cm_issuance_chg_90
- `r7`: ust2y_chg_7, stablecoin_supply_chg_90, fed_funds_chg_7, eth_ret_30, cm_exchange_supply_z365, ust10y_yahoo_lvl, move_z365, btc_ma_gap_100, cm_mvrv_z365, fear_greed_z365, btc_mom_30, eth_gap_200
- `r30`: fed_funds_lvl, move_z365, ust10y_yahoo_lvl, btc_vol_90, gold_gap_200, fed_funds_z365, cm_mvrv_z365, btc_mom_90, btc_ma_gap_100, btc_mom_180, vix_chg_30, eth_ret_30
- `m30`: fed_funds_lvl, btc_ma_gap_100, ust10y_yahoo_lvl, ust10y_yahoo_z365, btc_mom_180, cm_exchange_supply_z365, curve_10y2y_lvl, stablecoin_supply_chg_30, vix_chg_30, btc_mom_365, dxy_gap_200, oil_gap_200

## Data sources

| Series | Source | Kind | Lag (days) | From | To | Status |
|---|---|---|---|---|---|---|
| breakeven5y | FRED | | | | | failed: HTTPError: 403 Client Error: Forbidden for url: https://fred.stlouisfed.org/graph/fredgrap |
| btc | Yahoo Finance | price | 0 | 2014-09-17 | 2026-12-19 | ok |
| btc_volume | Yahoo Finance | count | 0 | 2014-09-17 | 2026-12-19 | ok |
| cm_active_addresses | Coin Metrics community API | count | 1 | 2013-01-01 | 2026-12-18 | ok |
| cm_exchange_inflow | Coin Metrics community API | count | 1 | 2013-01-01 | 2026-12-18 | ok |
| cm_exchange_outflow | Coin Metrics community API | count | 1 | 2013-01-01 | 2026-12-18 | ok |
| cm_exchange_supply | Coin Metrics community API | count | 1 | 2013-01-01 | 2026-12-18 | ok |
| cm_hashrate | Coin Metrics community API | count | 1 | 2013-01-01 | 2026-12-18 | ok |
| cm_issuance | Coin Metrics community API | count | 1 | 2013-01-01 | 2026-12-18 | ok |
| cm_mvrv | Coin Metrics community API | level | 1 | 2013-01-01 | 2026-12-18 | ok |
| cm_price | Coin Metrics community API | price | 1 | 2013-01-01 | 2026-12-18 | ok |
| cm_tx_count | Coin Metrics community API | count | 1 | 2013-01-01 | 2026-12-18 | ok |
| coin | Yahoo Finance | price | 0 | 2021-04-14 | 2026-12-18 | ok |
| curve_10y2y | FRED (St. Louis Fed) | level | 1 | 2010-01-04 | 2026-12-18 | ok |
| dxy | Yahoo Finance | price | 0 | 2013-01-02 | 2026-12-18 | ok |
| emu_us | FRED | | | | | failed: HTTPError: 403 Client Error: Forbidden for url: https://fred.stlouisfed.org/graph/fredgrap |
| epu_us | FRED | | | | | failed: HTTPError: 403 Client Error: Forbidden for url: https://fred.stlouisfed.org/graph/fredgrap |
| eth | Yahoo Finance | price | 0 | 2017-11-09 | 2026-12-19 | ok |
| fear_greed | alternative.me | level | 0 | 2018-02-01 | 2026-12-19 | ok |
| fed_balance_sheet | FRED | | | | | failed: HTTPError: 403 Client Error: Forbidden for url: https://fred.stlouisfed.org/graph/fredgrap |
| fed_funds | FRED (St. Louis Fed) | level | 1 | 2010-01-01 | 2026-12-17 | ok |
| fin_conditions | FRED | | | | | failed: HTTPError: 403 Client Error: Forbidden for url: https://fred.stlouisfed.org/graph/fredgrap |
| funding_rate | Binance or BitMEX | | | | | failed: RuntimeError: binance: Binance HTTP 451; bitmex: BitMEX HTTP 403 |
| gold | Yahoo Finance | price | 0 | 2013-01-02 | 2026-12-18 | ok |
| gpr | Caldara & Iacoviello GPR | level | 1 | 2010-01-01 | 2026-12-14 | ok |
| gpr_acts | Caldara & Iacoviello GPR | level | 1 | 2010-01-01 | 2026-12-14 | ok |
| gpr_threats | Caldara & Iacoviello GPR | level | 1 | 2010-01-01 | 2026-12-14 | ok |
| hy_spread | FRED (St. Louis Fed) | level | 1 | 2023-12-19 | 2026-12-17 | ok |
| m2 | FRED | | | | | failed: HTTPError: 403 Client Error: Forbidden for url: https://fred.stlouisfed.org/graph/fredgrap |
| move | Yahoo Finance | level | 0 | 2013-01-02 | 2026-12-18 | ok |
| mstr | Yahoo Finance | price | 0 | 2013-01-02 | 2026-12-18 | ok |
| nasdaq | Yahoo Finance | price | 0 | 2013-01-02 | 2026-12-18 | ok |
| news_tone_bitcoin | GDELT 2.0 DOC API | level | 1 | 2017-01-01 | 2026-12-19 | ok |
| news_tone_conflict | GDELT 2.0 DOC API | level | 1 | 2017-01-01 | 2026-12-19 | ok |
| news_tone_macro | GDELT 2.0 DOC API | level | 1 | 2017-01-01 | 2026-12-19 | ok |
| news_volume_bitcoin | GDELT 2.0 DOC API | count | 1 | 2017-01-01 | 2026-12-19 | ok |
| oil | Yahoo Finance | price | 0 | 2013-01-02 | 2026-12-18 | ok |
| reverse_repo | FRED | | | | | failed: HTTPError: 403 Client Error: Forbidden for url: https://fred.stlouisfed.org/graph/fredgrap |
| sp500 | Yahoo Finance | price | 0 | 2013-01-02 | 2026-12-18 | ok |
| stablecoin_supply | DefiLlama | count | 1 | 2017-11-29 | 2026-12-19 | ok |
| treasury_account | FRED | | | | | failed: HTTPError: 403 Client Error: Forbidden for url: https://fred.stlouisfed.org/graph/fredgrap |
| usd_broad | FRED | | | | | failed: HTTPError: 403 Client Error: Forbidden for url: https://fred.stlouisfed.org/graph/fredgrap |
| ust10y | FRED | | | | | failed: HTTPError: 403 Client Error: Forbidden for url: https://fred.stlouisfed.org/graph/fredgrap |
| ust10y_yahoo | Yahoo Finance | level | 0 | 2013-01-02 | 2026-12-18 | ok |
| ust2y | FRED (St. Louis Fed) | level | 1 | 2010-01-04 | 2026-12-17 | ok |
| vix | Yahoo Finance | level | 0 | 2013-01-02 | 2026-12-18 | ok |
| wiki_bitcoin | Wikimedia pageviews | count | 1 | 2015-07-01 | 2026-12-17 | ok |
| wiki_crypto | Wikimedia pageviews | count | 1 | 2015-07-01 | 2026-12-18 | ok |

Lag is the number of days a value is held back before the model may use it, so that only data that was public at the time enters each prediction.
