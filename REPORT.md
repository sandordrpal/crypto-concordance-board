# Live calibration of the board's typical-move ranges

Updated 2026-12-18 18:03 UTC. Rules and pass bands are fixed in [LIVE_TEST.md](https://github.com/sandordrpal/crypto-concordance-board/blob/main/research/LIVE_TEST.md) (R1-R4). Primary analysis: on-time forecasts from 2026-10-19; earlier rows are a run-in.

Coverage is the share of real moves that stayed inside the range. Confidence intervals (90%) are clustered by issue hour, because coins move together. PASS when the whole interval lies inside the band.

| Sample | Test | Horizon | Claimed | Forecasts | Issue hours | Coverage | 90% CI | Pass band | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| Primary (on time, from day 0) | R1 | next 1 h | 68% | 73350 | 1456 | 67.3% | 65.5–69.2% | 63–73% | PASS |
| Primary (on time, from day 0) | R2 | next 1 h | 95% | 73350 | 1456 | 94.7% | 93.7–95.7% | 92–98% | PASS |
| Primary (on time, from day 0) | R3 | next 24 h | 68% | 72200 | 1433 | 68.0% | 63.1–72.8% | 63–73% | PASS |
| Primary (on time, from day 0) | R4 | next 24 h | 95% | 72200 | 1433 | 93.3% | 90.4–96.1% | 92–98% | inconclusive |
| All rows from day 0, including back-filled | R1 | next 1 h | 68% | 76550 | 1458 | 67.3% | 65.5–69.2% | 63–73% | PASS |
| All rows from day 0, including back-filled | R2 | next 1 h | 95% | 76550 | 1458 | 94.7% | 93.7–95.7% | 92–98% | PASS |
| All rows from day 0, including back-filled | R3 | next 24 h | 68% | 75350 | 1435 | 68.0% | 63.1–72.8% | 63–73% | PASS |
| All rows from day 0, including back-filled | R4 | next 24 h | 95% | 75350 | 1435 | 93.3% | 90.4–96.1% | 92–98% | inconclusive |
| Run-in (before day 0) | R1 | next 1 h | 68% | 14250 | 281 | 71.0% | 67.6–74.5% | 63–73% | inconclusive |
| Run-in (before day 0) | R2 | next 1 h | 95% | 14250 | 281 | 95.2% | 93.6–96.8% | 92–98% | PASS |
| Run-in (before day 0) | R3 | next 24 h | 68% | 14250 | 281 | 72.1% | – | 63–73% | too few data yet |
| Run-in (before day 0) | R4 | next 24 h | 95% | 14250 | 281 | 97.3% | – | 92–98% | too few data yet |

Coins furthest from the 68% claim on the 24-hour range (primary sample):

| Coin | Coverage | Forecasts |
|---|---|---|
| BTC | 57% | 1444 |
| TRX | 61% | 1444 |
| BNB | 61% | 1444 |
| ETH | 62% | 1444 |
| ALGO | 63% | 1444 |
| INJ | 72% | 1444 |
| FIL | 72% | 1444 |
| WLD | 73% | 1444 |
| OP | 73% | 1444 |
| TIA | 74% | 1444 |

Information only, not investment advice.
