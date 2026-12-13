# Live calibration of the board's typical-move ranges

Updated 2026-12-13 06:03 UTC. Rules and pass bands are fixed in [LIVE_TEST.md](https://github.com/sandordrpal/crypto-concordance-board/blob/main/research/LIVE_TEST.md) (R1-R4). Primary analysis: on-time forecasts from 2026-10-19; earlier rows are a run-in.

Coverage is the share of real moves that stayed inside the range. Confidence intervals (90%) are clustered by issue hour, because coins move together. PASS when the whole interval lies inside the band.

| Sample | Test | Horizon | Claimed | Forecasts | Issue hours | Coverage | 90% CI | Pass band | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| Primary (on time, from day 0) | R1 | next 1 h | 68% | 66700 | 1324 | 67.0% | 65.0–69.0% | 63–73% | PASS |
| Primary (on time, from day 0) | R2 | next 1 h | 95% | 66700 | 1324 | 94.5% | 93.4–95.5% | 92–98% | PASS |
| Primary (on time, from day 0) | R3 | next 24 h | 68% | 65550 | 1301 | 67.9% | 62.7–73.0% | 63–73% | inconclusive |
| Primary (on time, from day 0) | R4 | next 24 h | 95% | 65550 | 1301 | 92.8% | 89.7–95.9% | 92–98% | inconclusive |
| All rows from day 0, including back-filled | R1 | next 1 h | 68% | 69650 | 1326 | 67.0% | 65.0–69.0% | 63–73% | PASS |
| All rows from day 0, including back-filled | R2 | next 1 h | 95% | 69650 | 1326 | 94.5% | 93.4–95.5% | 92–98% | PASS |
| All rows from day 0, including back-filled | R3 | next 24 h | 68% | 68450 | 1303 | 67.8% | 62.7–73.0% | 63–73% | inconclusive |
| All rows from day 0, including back-filled | R4 | next 24 h | 95% | 68450 | 1303 | 92.8% | 89.7–95.9% | 92–98% | inconclusive |
| Run-in (before day 0) | R1 | next 1 h | 68% | 14250 | 281 | 71.0% | 67.6–74.5% | 63–73% | inconclusive |
| Run-in (before day 0) | R2 | next 1 h | 95% | 14250 | 281 | 95.2% | 93.6–96.8% | 92–98% | PASS |
| Run-in (before day 0) | R3 | next 24 h | 68% | 14250 | 281 | 72.1% | – | 63–73% | too few data yet |
| Run-in (before day 0) | R4 | next 24 h | 95% | 14250 | 281 | 97.3% | – | 92–98% | too few data yet |

Coins furthest from the 68% claim on the 24-hour range (primary sample):

| Coin | Coverage | Forecasts |
|---|---|---|
| BTC | 56% | 1311 |
| TRX | 58% | 1311 |
| BNB | 60% | 1311 |
| SOL | 61% | 1311 |
| ETH | 62% | 1311 |
| DOT | 71% | 1311 |
| FIL | 74% | 1311 |
| OP | 74% | 1311 |
| TIA | 74% | 1311 |
| WLD | 75% | 1311 |

Information only, not investment advice.
