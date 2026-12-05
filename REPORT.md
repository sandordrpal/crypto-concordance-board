# Live calibration of the board's typical-move ranges

Updated 2026-12-05 04:02 UTC. Rules and pass bands are fixed in [LIVE_TEST.md](https://github.com/sandordrpal/crypto-concordance-board/blob/main/research/LIVE_TEST.md) (R1-R4). Primary analysis: on-time forecasts from 2026-10-19; earlier rows are a run-in.

Coverage is the share of real moves that stayed inside the range. Confidence intervals (90%) are clustered by issue hour, because coins move together. PASS when the whole interval lies inside the band.

| Sample | Test | Horizon | Claimed | Forecasts | Issue hours | Coverage | 90% CI | Pass band | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| Primary (on time, from day 0) | R1 | next 1 h | 68% | 57000 | 1130 | 67.2% | 65.1–69.4% | 63–73% | PASS |
| Primary (on time, from day 0) | R2 | next 1 h | 95% | 57000 | 1130 | 94.5% | 93.4–95.5% | 92–98% | PASS |
| Primary (on time, from day 0) | R3 | next 24 h | 68% | 55850 | 1107 | 68.1% | 62.8–73.4% | 63–73% | inconclusive |
| Primary (on time, from day 0) | R4 | next 24 h | 95% | 55850 | 1107 | 93.6% | 91.0–96.2% | 92–98% | inconclusive |
| All rows from day 0, including back-filled | R1 | next 1 h | 68% | 59550 | 1132 | 67.2% | 65.1–69.4% | 63–73% | PASS |
| All rows from day 0, including back-filled | R2 | next 1 h | 95% | 59550 | 1132 | 94.5% | 93.4–95.5% | 92–98% | PASS |
| All rows from day 0, including back-filled | R3 | next 24 h | 68% | 58350 | 1109 | 68.0% | 62.7–73.3% | 63–73% | inconclusive |
| All rows from day 0, including back-filled | R4 | next 24 h | 95% | 58350 | 1109 | 93.6% | 91.0–96.2% | 92–98% | inconclusive |
| Run-in (before day 0) | R1 | next 1 h | 68% | 14250 | 281 | 71.0% | 67.6–74.5% | 63–73% | inconclusive |
| Run-in (before day 0) | R2 | next 1 h | 95% | 14250 | 281 | 95.2% | 93.6–96.8% | 92–98% | PASS |
| Run-in (before day 0) | R3 | next 24 h | 68% | 14250 | 281 | 72.1% | – | 63–73% | too few data yet |
| Run-in (before day 0) | R4 | next 24 h | 95% | 14250 | 281 | 97.3% | – | 92–98% | too few data yet |

Coins furthest from the 68% claim on the 24-hour range (primary sample):

| Coin | Coverage | Forecasts |
|---|---|---|
| BTC | 56% | 1117 |
| TRX | 58% | 1117 |
| BNB | 60% | 1117 |
| ETH | 61% | 1117 |
| SOL | 62% | 1117 |
| FIL | 73% | 1117 |
| FET | 74% | 1117 |
| TIA | 74% | 1117 |
| OP | 74% | 1117 |
| WLD | 75% | 1117 |

Information only, not investment advice.
