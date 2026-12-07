# Live calibration of the board's typical-move ranges

Updated 2026-12-07 11:02 UTC. Rules and pass bands are fixed in [LIVE_TEST.md](https://github.com/sandordrpal/crypto-concordance-board/blob/main/research/LIVE_TEST.md) (R1-R4). Primary analysis: on-time forecasts from 2026-10-19; earlier rows are a run-in.

Coverage is the share of real moves that stayed inside the range. Confidence intervals (90%) are clustered by issue hour, because coins move together. PASS when the whole interval lies inside the band.

| Sample | Test | Horizon | Claimed | Forecasts | Issue hours | Coverage | 90% CI | Pass band | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| Primary (on time, from day 0) | R1 | next 1 h | 68% | 59750 | 1185 | 66.3% | 64.2–68.5% | 63–73% | PASS |
| Primary (on time, from day 0) | R2 | next 1 h | 95% | 59750 | 1185 | 94.1% | 92.9–95.2% | 92–98% | PASS |
| Primary (on time, from day 0) | R3 | next 24 h | 68% | 58600 | 1162 | 66.0% | 60.4–71.6% | 63–73% | inconclusive |
| Primary (on time, from day 0) | R4 | next 24 h | 95% | 58600 | 1162 | 92.0% | 88.6–95.4% | 92–98% | inconclusive |
| All rows from day 0, including back-filled | R1 | next 1 h | 68% | 62400 | 1187 | 66.3% | 64.2–68.5% | 63–73% | PASS |
| All rows from day 0, including back-filled | R2 | next 1 h | 95% | 62400 | 1187 | 94.1% | 92.9–95.2% | 92–98% | PASS |
| All rows from day 0, including back-filled | R3 | next 24 h | 68% | 61200 | 1164 | 66.0% | 60.4–71.6% | 63–73% | inconclusive |
| All rows from day 0, including back-filled | R4 | next 24 h | 95% | 61200 | 1164 | 92.0% | 88.6–95.4% | 92–98% | inconclusive |
| Run-in (before day 0) | R1 | next 1 h | 68% | 14250 | 281 | 71.0% | 67.6–74.5% | 63–73% | inconclusive |
| Run-in (before day 0) | R2 | next 1 h | 95% | 14250 | 281 | 95.2% | 93.6–96.8% | 92–98% | PASS |
| Run-in (before day 0) | R3 | next 24 h | 68% | 14250 | 281 | 72.1% | – | 63–73% | too few data yet |
| Run-in (before day 0) | R4 | next 24 h | 95% | 14250 | 281 | 97.3% | – | 92–98% | too few data yet |

Coins furthest from the 68% claim on the 24-hour range (primary sample):

| Coin | Coverage | Forecasts |
|---|---|---|
| BTC | 54% | 1172 |
| TRX | 55% | 1172 |
| BNB | 58% | 1172 |
| ETH | 59% | 1172 |
| SOL | 60% | 1172 |
| FIL | 72% | 1172 |
| OP | 72% | 1172 |
| TIA | 72% | 1172 |
| FET | 73% | 1172 |
| WLD | 73% | 1172 |

Information only, not investment advice.
