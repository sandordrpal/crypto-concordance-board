# Live calibration of the board's typical-move ranges

Updated 2026-12-18 06:03 UTC. Rules and pass bands are fixed in [LIVE_TEST.md](https://github.com/sandordrpal/crypto-concordance-board/blob/main/research/LIVE_TEST.md) (R1-R4). Primary analysis: on-time forecasts from 2026-10-19; earlier rows are a run-in.

Coverage is the share of real moves that stayed inside the range. Confidence intervals (90%) are clustered by issue hour, because coins move together. PASS when the whole interval lies inside the band.

| Sample | Test | Horizon | Claimed | Forecasts | Issue hours | Coverage | 90% CI | Pass band | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| Primary (on time, from day 0) | R1 | next 1 h | 68% | 72750 | 1444 | 67.3% | 65.4–69.2% | 63–73% | PASS |
| Primary (on time, from day 0) | R2 | next 1 h | 95% | 72750 | 1444 | 94.7% | 93.7–95.6% | 92–98% | PASS |
| Primary (on time, from day 0) | R3 | next 24 h | 68% | 71600 | 1421 | 67.8% | 62.9–72.7% | 63–73% | inconclusive |
| Primary (on time, from day 0) | R4 | next 24 h | 95% | 71600 | 1421 | 93.2% | 90.3–96.1% | 92–98% | inconclusive |
| All rows from day 0, including back-filled | R1 | next 1 h | 68% | 75950 | 1446 | 67.3% | 65.4–69.1% | 63–73% | PASS |
| All rows from day 0, including back-filled | R2 | next 1 h | 95% | 75950 | 1446 | 94.7% | 93.7–95.6% | 92–98% | PASS |
| All rows from day 0, including back-filled | R3 | next 24 h | 68% | 74750 | 1423 | 67.8% | 62.9–72.7% | 63–73% | inconclusive |
| All rows from day 0, including back-filled | R4 | next 24 h | 95% | 74750 | 1423 | 93.2% | 90.3–96.1% | 92–98% | inconclusive |
| Run-in (before day 0) | R1 | next 1 h | 68% | 14250 | 281 | 71.0% | 67.6–74.5% | 63–73% | inconclusive |
| Run-in (before day 0) | R2 | next 1 h | 95% | 14250 | 281 | 95.2% | 93.6–96.8% | 92–98% | PASS |
| Run-in (before day 0) | R3 | next 24 h | 68% | 14250 | 281 | 72.1% | – | 63–73% | too few data yet |
| Run-in (before day 0) | R4 | next 24 h | 95% | 14250 | 281 | 97.3% | – | 92–98% | too few data yet |

Coins furthest from the 68% claim on the 24-hour range (primary sample):

| Coin | Coverage | Forecasts |
|---|---|---|
| BTC | 56% | 1432 |
| TRX | 60% | 1432 |
| BNB | 61% | 1432 |
| ETH | 61% | 1432 |
| ETC | 62% | 1432 |
| INJ | 72% | 1432 |
| FIL | 72% | 1432 |
| OP | 73% | 1432 |
| WLD | 73% | 1432 |
| TIA | 74% | 1432 |

Information only, not investment advice.
