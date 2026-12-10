# Live calibration of the board's typical-move ranges

Updated 2026-12-10 02:03 UTC. Rules and pass bands are fixed in [LIVE_TEST.md](https://github.com/sandordrpal/crypto-concordance-board/blob/main/research/LIVE_TEST.md) (R1-R4). Primary analysis: on-time forecasts from 2026-10-19; earlier rows are a run-in.

Coverage is the share of real moves that stayed inside the range. Confidence intervals (90%) are clustered by issue hour, because coins move together. PASS when the whole interval lies inside the band.

| Sample | Test | Horizon | Claimed | Forecasts | Issue hours | Coverage | 90% CI | Pass band | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| Primary (on time, from day 0) | R1 | next 1 h | 68% | 62900 | 1248 | 66.5% | 64.5–68.6% | 63–73% | PASS |
| Primary (on time, from day 0) | R2 | next 1 h | 95% | 62900 | 1248 | 94.2% | 93.1–95.3% | 92–98% | PASS |
| Primary (on time, from day 0) | R3 | next 24 h | 68% | 61750 | 1225 | 67.0% | 61.6–72.3% | 63–73% | inconclusive |
| Primary (on time, from day 0) | R4 | next 24 h | 95% | 61750 | 1225 | 92.3% | 89.1–95.6% | 92–98% | inconclusive |
| All rows from day 0, including back-filled | R1 | next 1 h | 68% | 65700 | 1250 | 66.5% | 64.4–68.6% | 63–73% | PASS |
| All rows from day 0, including back-filled | R2 | next 1 h | 95% | 65700 | 1250 | 94.2% | 93.1–95.3% | 92–98% | PASS |
| All rows from day 0, including back-filled | R3 | next 24 h | 68% | 64500 | 1227 | 67.0% | 61.6–72.3% | 63–73% | inconclusive |
| All rows from day 0, including back-filled | R4 | next 24 h | 95% | 64500 | 1227 | 92.3% | 89.1–95.6% | 92–98% | inconclusive |
| Run-in (before day 0) | R1 | next 1 h | 68% | 14250 | 281 | 71.0% | 67.6–74.5% | 63–73% | inconclusive |
| Run-in (before day 0) | R2 | next 1 h | 95% | 14250 | 281 | 95.2% | 93.6–96.8% | 92–98% | PASS |
| Run-in (before day 0) | R3 | next 24 h | 68% | 14250 | 281 | 72.1% | – | 63–73% | too few data yet |
| Run-in (before day 0) | R4 | next 24 h | 95% | 14250 | 281 | 97.3% | – | 92–98% | too few data yet |

Coins furthest from the 68% claim on the 24-hour range (primary sample):

| Coin | Coverage | Forecasts |
|---|---|---|
| BTC | 55% | 1235 |
| TRX | 57% | 1235 |
| BNB | 59% | 1235 |
| ETH | 60% | 1235 |
| SOL | 61% | 1235 |
| FET | 71% | 1235 |
| OP | 72% | 1235 |
| FIL | 73% | 1235 |
| TIA | 73% | 1235 |
| WLD | 74% | 1235 |

Information only, not investment advice.
