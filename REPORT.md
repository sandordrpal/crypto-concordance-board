# Live calibration of the board's typical-move ranges

Updated 2026-12-05 21:03 UTC. Rules and pass bands are fixed in [LIVE_TEST.md](https://github.com/sandordrpal/crypto-concordance-board/blob/main/research/LIVE_TEST.md) (R1-R4). Primary analysis: on-time forecasts from 2026-10-19; earlier rows are a run-in.

Coverage is the share of real moves that stayed inside the range. Confidence intervals (90%) are clustered by issue hour, because coins move together. PASS when the whole interval lies inside the band.

| Sample | Test | Horizon | Claimed | Forecasts | Issue hours | Coverage | 90% CI | Pass band | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| Primary (on time, from day 0) | R1 | next 1 h | 68% | 57850 | 1147 | 66.8% | 64.6–69.0% | 63–73% | PASS |
| Primary (on time, from day 0) | R2 | next 1 h | 95% | 57850 | 1147 | 94.1% | 92.9–95.3% | 92–98% | PASS |
| Primary (on time, from day 0) | R3 | next 24 h | 68% | 56700 | 1124 | 67.1% | 61.5–72.6% | 63–73% | inconclusive |
| Primary (on time, from day 0) | R4 | next 24 h | 95% | 56700 | 1124 | 92.3% | 88.9–95.8% | 92–98% | inconclusive |
| All rows from day 0, including back-filled | R1 | next 1 h | 68% | 60400 | 1149 | 66.8% | 64.6–68.9% | 63–73% | PASS |
| All rows from day 0, including back-filled | R2 | next 1 h | 95% | 60400 | 1149 | 94.1% | 92.9–95.3% | 92–98% | PASS |
| All rows from day 0, including back-filled | R3 | next 24 h | 68% | 59200 | 1126 | 67.0% | 61.5–72.6% | 63–73% | inconclusive |
| All rows from day 0, including back-filled | R4 | next 24 h | 95% | 59200 | 1126 | 92.3% | 88.9–95.8% | 92–98% | inconclusive |
| Run-in (before day 0) | R1 | next 1 h | 68% | 14250 | 281 | 71.0% | 67.6–74.5% | 63–73% | inconclusive |
| Run-in (before day 0) | R2 | next 1 h | 95% | 14250 | 281 | 95.2% | 93.6–96.8% | 92–98% | PASS |
| Run-in (before day 0) | R3 | next 24 h | 68% | 14250 | 281 | 72.1% | – | 63–73% | too few data yet |
| Run-in (before day 0) | R4 | next 24 h | 95% | 14250 | 281 | 97.3% | – | 92–98% | too few data yet |

Coins furthest from the 68% claim on the 24-hour range (primary sample):

| Coin | Coverage | Forecasts |
|---|---|---|
| BTC | 55% | 1134 |
| TRX | 57% | 1134 |
| BNB | 59% | 1134 |
| ETH | 60% | 1134 |
| SOL | 61% | 1134 |
| FIL | 72% | 1134 |
| FET | 72% | 1134 |
| TIA | 73% | 1134 |
| OP | 73% | 1134 |
| WLD | 74% | 1134 |

Information only, not investment advice.
