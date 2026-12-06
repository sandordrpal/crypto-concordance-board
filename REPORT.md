# Live calibration of the board's typical-move ranges

Updated 2026-12-06 22:03 UTC. Rules and pass bands are fixed in [LIVE_TEST.md](https://github.com/sandordrpal/crypto-concordance-board/blob/main/research/LIVE_TEST.md) (R1-R4). Primary analysis: on-time forecasts from 2026-10-19; earlier rows are a run-in.

Coverage is the share of real moves that stayed inside the range. Confidence intervals (90%) are clustered by issue hour, because coins move together. PASS when the whole interval lies inside the band.

| Sample | Test | Horizon | Claimed | Forecasts | Issue hours | Coverage | 90% CI | Pass band | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| Primary (on time, from day 0) | R1 | next 1 h | 68% | 59100 | 1172 | 66.4% | 64.3–68.6% | 63–73% | PASS |
| Primary (on time, from day 0) | R2 | next 1 h | 95% | 59100 | 1172 | 94.0% | 92.9–95.2% | 92–98% | PASS |
| Primary (on time, from day 0) | R3 | next 24 h | 68% | 57950 | 1149 | 66.5% | 60.9–72.0% | 63–73% | inconclusive |
| Primary (on time, from day 0) | R4 | next 24 h | 95% | 57950 | 1149 | 92.0% | 88.5–95.4% | 92–98% | inconclusive |
| All rows from day 0, including back-filled | R1 | next 1 h | 68% | 61700 | 1174 | 66.4% | 64.2–68.6% | 63–73% | PASS |
| All rows from day 0, including back-filled | R2 | next 1 h | 95% | 61700 | 1174 | 94.0% | 92.9–95.2% | 92–98% | PASS |
| All rows from day 0, including back-filled | R3 | next 24 h | 68% | 60500 | 1151 | 66.4% | 60.9–72.0% | 63–73% | inconclusive |
| All rows from day 0, including back-filled | R4 | next 24 h | 95% | 60500 | 1151 | 92.0% | 88.5–95.4% | 92–98% | inconclusive |
| Run-in (before day 0) | R1 | next 1 h | 68% | 14250 | 281 | 71.0% | 67.6–74.5% | 63–73% | inconclusive |
| Run-in (before day 0) | R2 | next 1 h | 95% | 14250 | 281 | 95.2% | 93.6–96.8% | 92–98% | PASS |
| Run-in (before day 0) | R3 | next 24 h | 68% | 14250 | 281 | 72.1% | – | 63–73% | too few data yet |
| Run-in (before day 0) | R4 | next 24 h | 95% | 14250 | 281 | 97.3% | – | 92–98% | too few data yet |

Coins furthest from the 68% claim on the 24-hour range (primary sample):

| Coin | Coverage | Forecasts |
|---|---|---|
| BTC | 55% | 1159 |
| TRX | 56% | 1159 |
| BNB | 58% | 1159 |
| ETH | 60% | 1159 |
| SOL | 61% | 1159 |
| FIL | 72% | 1159 |
| FET | 72% | 1159 |
| OP | 72% | 1159 |
| TIA | 72% | 1159 |
| WLD | 74% | 1159 |

Information only, not investment advice.
