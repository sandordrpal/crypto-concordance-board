# Live calibration of the board's typical-move ranges

Updated 2026-12-12 06:03 UTC. Rules and pass bands are fixed in [LIVE_TEST.md](https://github.com/sandordrpal/crypto-concordance-board/blob/main/research/LIVE_TEST.md) (R1-R4). Primary analysis: on-time forecasts from 2026-10-19; earlier rows are a run-in.

Coverage is the share of real moves that stayed inside the range. Confidence intervals (90%) are clustered by issue hour, because coins move together. PASS when the whole interval lies inside the band.

| Sample | Test | Horizon | Claimed | Forecasts | Issue hours | Coverage | 90% CI | Pass band | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| Primary (on time, from day 0) | R1 | next 1 h | 68% | 65500 | 1300 | 66.7% | 64.7–68.7% | 63–73% | PASS |
| Primary (on time, from day 0) | R2 | next 1 h | 95% | 65500 | 1300 | 94.4% | 93.3–95.4% | 92–98% | PASS |
| Primary (on time, from day 0) | R3 | next 24 h | 68% | 64350 | 1277 | 67.4% | 62.2–72.6% | 63–73% | inconclusive |
| Primary (on time, from day 0) | R4 | next 24 h | 95% | 64350 | 1277 | 92.6% | 89.5–95.8% | 92–98% | inconclusive |
| All rows from day 0, including back-filled | R1 | next 1 h | 68% | 68400 | 1302 | 66.7% | 64.7–68.7% | 63–73% | PASS |
| All rows from day 0, including back-filled | R2 | next 1 h | 95% | 68400 | 1302 | 94.4% | 93.3–95.4% | 92–98% | PASS |
| All rows from day 0, including back-filled | R3 | next 24 h | 68% | 67200 | 1279 | 67.4% | 62.2–72.5% | 63–73% | inconclusive |
| All rows from day 0, including back-filled | R4 | next 24 h | 95% | 67200 | 1279 | 92.6% | 89.5–95.8% | 92–98% | inconclusive |
| Run-in (before day 0) | R1 | next 1 h | 68% | 14250 | 281 | 71.0% | 67.6–74.5% | 63–73% | inconclusive |
| Run-in (before day 0) | R2 | next 1 h | 95% | 14250 | 281 | 95.2% | 93.6–96.8% | 92–98% | PASS |
| Run-in (before day 0) | R3 | next 24 h | 68% | 14250 | 281 | 72.1% | – | 63–73% | too few data yet |
| Run-in (before day 0) | R4 | next 24 h | 95% | 14250 | 281 | 97.3% | – | 92–98% | too few data yet |

Coins furthest from the 68% claim on the 24-hour range (primary sample):

| Coin | Coverage | Forecasts |
|---|---|---|
| BTC | 55% | 1287 |
| TRX | 59% | 1287 |
| BNB | 59% | 1287 |
| SOL | 60% | 1287 |
| ETH | 61% | 1287 |
| SUI | 71% | 1287 |
| FIL | 73% | 1287 |
| OP | 73% | 1287 |
| TIA | 74% | 1287 |
| WLD | 75% | 1287 |

Information only, not investment advice.
