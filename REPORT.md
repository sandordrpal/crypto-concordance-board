# Live calibration of the board's typical-move ranges

Updated 2026-12-14 03:03 UTC. Rules and pass bands are fixed in [LIVE_TEST.md](https://github.com/sandordrpal/crypto-concordance-board/blob/main/research/LIVE_TEST.md) (R1-R4). Primary analysis: on-time forecasts from 2026-10-19; earlier rows are a run-in.

Coverage is the share of real moves that stayed inside the range. Confidence intervals (90%) are clustered by issue hour, because coins move together. PASS when the whole interval lies inside the band.

| Sample | Test | Horizon | Claimed | Forecasts | Issue hours | Coverage | 90% CI | Pass band | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| Primary (on time, from day 0) | R1 | next 1 h | 68% | 67750 | 1345 | 67.3% | 65.3–69.3% | 63–73% | PASS |
| Primary (on time, from day 0) | R2 | next 1 h | 95% | 67750 | 1345 | 94.5% | 93.5–95.6% | 92–98% | PASS |
| Primary (on time, from day 0) | R3 | next 24 h | 68% | 66600 | 1322 | 68.3% | 63.2–73.4% | 63–73% | inconclusive |
| Primary (on time, from day 0) | R4 | next 24 h | 95% | 66600 | 1322 | 92.9% | 89.8–95.9% | 92–98% | inconclusive |
| All rows from day 0, including back-filled | R1 | next 1 h | 68% | 70750 | 1347 | 67.3% | 65.3–69.3% | 63–73% | PASS |
| All rows from day 0, including back-filled | R2 | next 1 h | 95% | 70750 | 1347 | 94.5% | 93.5–95.6% | 92–98% | PASS |
| All rows from day 0, including back-filled | R3 | next 24 h | 68% | 69550 | 1324 | 68.3% | 63.2–73.3% | 63–73% | inconclusive |
| All rows from day 0, including back-filled | R4 | next 24 h | 95% | 69550 | 1324 | 92.9% | 89.8–95.9% | 92–98% | inconclusive |
| Run-in (before day 0) | R1 | next 1 h | 68% | 14250 | 281 | 71.0% | 67.6–74.5% | 63–73% | inconclusive |
| Run-in (before day 0) | R2 | next 1 h | 95% | 14250 | 281 | 95.2% | 93.6–96.8% | 92–98% | PASS |
| Run-in (before day 0) | R3 | next 24 h | 68% | 14250 | 281 | 72.1% | – | 63–73% | too few data yet |
| Run-in (before day 0) | R4 | next 24 h | 95% | 14250 | 281 | 97.3% | – | 92–98% | too few data yet |

Coins furthest from the 68% claim on the 24-hour range (primary sample):

| Coin | Coverage | Forecasts |
|---|---|---|
| BTC | 57% | 1332 |
| TRX | 58% | 1332 |
| BNB | 61% | 1332 |
| SOL | 62% | 1332 |
| ETH | 62% | 1332 |
| DOT | 72% | 1332 |
| FIL | 74% | 1332 |
| OP | 74% | 1332 |
| TIA | 75% | 1332 |
| WLD | 75% | 1332 |

Information only, not investment advice.
