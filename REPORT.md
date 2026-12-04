# Live calibration of the board's typical-move ranges

Updated 2026-12-04 07:02 UTC. Rules and pass bands are fixed in [LIVE_TEST.md](https://github.com/sandordrpal/crypto-concordance-board/blob/main/research/LIVE_TEST.md) (R1-R4). Primary analysis: on-time forecasts from 2026-10-19; earlier rows are a run-in.

Coverage is the share of real moves that stayed inside the range. Confidence intervals (90%) are clustered by issue hour, because coins move together. PASS when the whole interval lies inside the band.

| Sample | Test | Horizon | Claimed | Forecasts | Issue hours | Coverage | 90% CI | Pass band | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| Primary (on time, from day 0) | R1 | next 1 h | 68% | 55950 | 1109 | 67.8% | 65.7–69.9% | 63–73% | PASS |
| Primary (on time, from day 0) | R2 | next 1 h | 95% | 55950 | 1109 | 94.8% | 93.8–95.8% | 92–98% | PASS |
| Primary (on time, from day 0) | R3 | next 24 h | 68% | 54800 | 1086 | 68.7% | 63.4–74.0% | 63–73% | inconclusive |
| Primary (on time, from day 0) | R4 | next 24 h | 95% | 54800 | 1086 | 94.2% | 91.7–96.7% | 92–98% | inconclusive |
| All rows from day 0, including back-filled | R1 | next 1 h | 68% | 58450 | 1111 | 67.8% | 65.7–69.9% | 63–73% | PASS |
| All rows from day 0, including back-filled | R2 | next 1 h | 95% | 58450 | 1111 | 94.8% | 93.8–95.8% | 92–98% | PASS |
| All rows from day 0, including back-filled | R3 | next 24 h | 68% | 57250 | 1088 | 68.7% | 63.4–74.0% | 63–73% | inconclusive |
| All rows from day 0, including back-filled | R4 | next 24 h | 95% | 57250 | 1088 | 94.2% | 91.7–96.7% | 92–98% | inconclusive |
| Run-in (before day 0) | R1 | next 1 h | 68% | 14250 | 281 | 71.0% | 67.6–74.5% | 63–73% | inconclusive |
| Run-in (before day 0) | R2 | next 1 h | 95% | 14250 | 281 | 95.2% | 93.6–96.8% | 92–98% | PASS |
| Run-in (before day 0) | R3 | next 24 h | 68% | 14250 | 281 | 72.1% | – | 63–73% | too few data yet |
| Run-in (before day 0) | R4 | next 24 h | 95% | 14250 | 281 | 97.3% | – | 92–98% | too few data yet |

Coins furthest from the 68% claim on the 24-hour range (primary sample):

| Coin | Coverage | Forecasts |
|---|---|---|
| BTC | 57% | 1096 |
| TRX | 58% | 1096 |
| BNB | 60% | 1096 |
| ETH | 61% | 1096 |
| SOL | 63% | 1096 |
| FIL | 74% | 1096 |
| FET | 74% | 1096 |
| OP | 75% | 1096 |
| TIA | 75% | 1096 |
| WLD | 76% | 1096 |

Information only, not investment advice.
