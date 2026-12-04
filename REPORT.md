# Live calibration of the board's typical-move ranges

Updated 2026-12-04 18:02 UTC. Rules and pass bands are fixed in [LIVE_TEST.md](https://github.com/sandordrpal/crypto-concordance-board/blob/main/research/LIVE_TEST.md) (R1-R4). Primary analysis: on-time forecasts from 2026-10-19; earlier rows are a run-in.

Coverage is the share of real moves that stayed inside the range. Confidence intervals (90%) are clustered by issue hour, because coins move together. PASS when the whole interval lies inside the band.

| Sample | Test | Horizon | Claimed | Forecasts | Issue hours | Coverage | 90% CI | Pass band | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| Primary (on time, from day 0) | R1 | next 1 h | 68% | 56500 | 1120 | 67.6% | 65.5–69.7% | 63–73% | PASS |
| Primary (on time, from day 0) | R2 | next 1 h | 95% | 56500 | 1120 | 94.8% | 93.7–95.8% | 92–98% | PASS |
| Primary (on time, from day 0) | R3 | next 24 h | 68% | 55350 | 1097 | 68.6% | 63.3–73.9% | 63–73% | inconclusive |
| Primary (on time, from day 0) | R4 | next 24 h | 95% | 55350 | 1097 | 94.1% | 91.7–96.6% | 92–98% | inconclusive |
| All rows from day 0, including back-filled | R1 | next 1 h | 68% | 59000 | 1122 | 67.6% | 65.5–69.7% | 63–73% | PASS |
| All rows from day 0, including back-filled | R2 | next 1 h | 95% | 59000 | 1122 | 94.8% | 93.8–95.8% | 92–98% | PASS |
| All rows from day 0, including back-filled | R3 | next 24 h | 68% | 57800 | 1099 | 68.6% | 63.3–73.8% | 63–73% | inconclusive |
| All rows from day 0, including back-filled | R4 | next 24 h | 95% | 57800 | 1099 | 94.2% | 91.7–96.6% | 92–98% | inconclusive |
| Run-in (before day 0) | R1 | next 1 h | 68% | 14250 | 281 | 71.0% | 67.6–74.5% | 63–73% | inconclusive |
| Run-in (before day 0) | R2 | next 1 h | 95% | 14250 | 281 | 95.2% | 93.6–96.8% | 92–98% | PASS |
| Run-in (before day 0) | R3 | next 24 h | 68% | 14250 | 281 | 72.1% | – | 63–73% | too few data yet |
| Run-in (before day 0) | R4 | next 24 h | 95% | 14250 | 281 | 97.3% | – | 92–98% | too few data yet |

Coins furthest from the 68% claim on the 24-hour range (primary sample):

| Coin | Coverage | Forecasts |
|---|---|---|
| BTC | 56% | 1107 |
| TRX | 58% | 1107 |
| BNB | 60% | 1107 |
| ETH | 62% | 1107 |
| SOL | 63% | 1107 |
| FIL | 74% | 1107 |
| FET | 74% | 1107 |
| OP | 75% | 1107 |
| TIA | 75% | 1107 |
| WLD | 76% | 1107 |

Information only, not investment advice.
