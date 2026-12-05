# Live calibration of the board's typical-move ranges

Updated 2026-12-05 13:03 UTC. Rules and pass bands are fixed in [LIVE_TEST.md](https://github.com/sandordrpal/crypto-concordance-board/blob/main/research/LIVE_TEST.md) (R1-R4). Primary analysis: on-time forecasts from 2026-10-19; earlier rows are a run-in.

Coverage is the share of real moves that stayed inside the range. Confidence intervals (90%) are clustered by issue hour, because coins move together. PASS when the whole interval lies inside the band.

| Sample | Test | Horizon | Claimed | Forecasts | Issue hours | Coverage | 90% CI | Pass band | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| Primary (on time, from day 0) | R1 | next 1 h | 68% | 57450 | 1139 | 67.1% | 64.9–69.2% | 63–73% | PASS |
| Primary (on time, from day 0) | R2 | next 1 h | 95% | 57450 | 1139 | 94.4% | 93.3–95.5% | 92–98% | PASS |
| Primary (on time, from day 0) | R3 | next 24 h | 68% | 56300 | 1116 | 67.5% | 62.1–73.0% | 63–73% | inconclusive |
| Primary (on time, from day 0) | R4 | next 24 h | 95% | 56300 | 1116 | 92.9% | 89.8–95.9% | 92–98% | inconclusive |
| All rows from day 0, including back-filled | R1 | next 1 h | 68% | 60000 | 1141 | 67.0% | 64.9–69.2% | 63–73% | PASS |
| All rows from day 0, including back-filled | R2 | next 1 h | 95% | 60000 | 1141 | 94.4% | 93.3–95.5% | 92–98% | PASS |
| All rows from day 0, including back-filled | R3 | next 24 h | 68% | 58800 | 1118 | 67.5% | 62.1–72.9% | 63–73% | inconclusive |
| All rows from day 0, including back-filled | R4 | next 24 h | 95% | 58800 | 1118 | 92.9% | 89.9–95.9% | 92–98% | inconclusive |
| Run-in (before day 0) | R1 | next 1 h | 68% | 14250 | 281 | 71.0% | 67.6–74.5% | 63–73% | inconclusive |
| Run-in (before day 0) | R2 | next 1 h | 95% | 14250 | 281 | 95.2% | 93.6–96.8% | 92–98% | PASS |
| Run-in (before day 0) | R3 | next 24 h | 68% | 14250 | 281 | 72.1% | – | 63–73% | too few data yet |
| Run-in (before day 0) | R4 | next 24 h | 95% | 14250 | 281 | 97.3% | – | 92–98% | too few data yet |

Coins furthest from the 68% claim on the 24-hour range (primary sample):

| Coin | Coverage | Forecasts |
|---|---|---|
| BTC | 55% | 1126 |
| TRX | 57% | 1126 |
| BNB | 59% | 1126 |
| ETH | 61% | 1126 |
| SOL | 62% | 1126 |
| FIL | 73% | 1126 |
| FET | 73% | 1126 |
| TIA | 74% | 1126 |
| OP | 74% | 1126 |
| WLD | 75% | 1126 |

Information only, not investment advice.
