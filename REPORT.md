# Live calibration of the board's typical-move ranges

Updated 2026-12-05 18:02 UTC. Rules and pass bands are fixed in [LIVE_TEST.md](https://github.com/sandordrpal/crypto-concordance-board/blob/main/research/LIVE_TEST.md) (R1-R4). Primary analysis: on-time forecasts from 2026-10-19; earlier rows are a run-in.

Coverage is the share of real moves that stayed inside the range. Confidence intervals (90%) are clustered by issue hour, because coins move together. PASS when the whole interval lies inside the band.

| Sample | Test | Horizon | Claimed | Forecasts | Issue hours | Coverage | 90% CI | Pass band | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| Primary (on time, from day 0) | R1 | next 1 h | 68% | 57700 | 1144 | 66.8% | 64.7–69.0% | 63–73% | PASS |
| Primary (on time, from day 0) | R2 | next 1 h | 95% | 57700 | 1144 | 94.1% | 92.9–95.3% | 92–98% | PASS |
| Primary (on time, from day 0) | R3 | next 24 h | 68% | 56550 | 1121 | 67.2% | 61.7–72.8% | 63–73% | inconclusive |
| Primary (on time, from day 0) | R4 | next 24 h | 95% | 56550 | 1121 | 92.5% | 89.2–95.8% | 92–98% | inconclusive |
| All rows from day 0, including back-filled | R1 | next 1 h | 68% | 60250 | 1146 | 66.8% | 64.7–69.0% | 63–73% | PASS |
| All rows from day 0, including back-filled | R2 | next 1 h | 95% | 60250 | 1146 | 94.1% | 93.0–95.3% | 92–98% | PASS |
| All rows from day 0, including back-filled | R3 | next 24 h | 68% | 59050 | 1123 | 67.2% | 61.7–72.7% | 63–73% | inconclusive |
| All rows from day 0, including back-filled | R4 | next 24 h | 95% | 59050 | 1123 | 92.5% | 89.2–95.8% | 92–98% | inconclusive |
| Run-in (before day 0) | R1 | next 1 h | 68% | 14250 | 281 | 71.0% | 67.6–74.5% | 63–73% | inconclusive |
| Run-in (before day 0) | R2 | next 1 h | 95% | 14250 | 281 | 95.2% | 93.6–96.8% | 92–98% | PASS |
| Run-in (before day 0) | R3 | next 24 h | 68% | 14250 | 281 | 72.1% | – | 63–73% | too few data yet |
| Run-in (before day 0) | R4 | next 24 h | 95% | 14250 | 281 | 97.3% | – | 92–98% | too few data yet |

Coins furthest from the 68% claim on the 24-hour range (primary sample):

| Coin | Coverage | Forecasts |
|---|---|---|
| BTC | 55% | 1131 |
| TRX | 57% | 1131 |
| BNB | 59% | 1131 |
| ETH | 60% | 1131 |
| SOL | 62% | 1131 |
| FIL | 73% | 1131 |
| FET | 73% | 1131 |
| TIA | 73% | 1131 |
| OP | 73% | 1131 |
| WLD | 75% | 1131 |

Information only, not investment advice.
