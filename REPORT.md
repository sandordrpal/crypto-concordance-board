# Live calibration of the board's typical-move ranges

Updated 2026-12-10 22:02 UTC. Rules and pass bands are fixed in [LIVE_TEST.md](https://github.com/sandordrpal/crypto-concordance-board/blob/main/research/LIVE_TEST.md) (R1-R4). Primary analysis: on-time forecasts from 2026-10-19; earlier rows are a run-in.

Coverage is the share of real moves that stayed inside the range. Confidence intervals (90%) are clustered by issue hour, because coins move together. PASS when the whole interval lies inside the band.

| Sample | Test | Horizon | Claimed | Forecasts | Issue hours | Coverage | 90% CI | Pass band | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| Primary (on time, from day 0) | R1 | next 1 h | 68% | 63900 | 1268 | 66.6% | 64.5–68.6% | 63–73% | PASS |
| Primary (on time, from day 0) | R2 | next 1 h | 95% | 63900 | 1268 | 94.3% | 93.2–95.4% | 92–98% | PASS |
| Primary (on time, from day 0) | R3 | next 24 h | 68% | 62750 | 1245 | 67.3% | 62.0–72.6% | 63–73% | inconclusive |
| Primary (on time, from day 0) | R4 | next 24 h | 95% | 62750 | 1245 | 92.5% | 89.2–95.7% | 92–98% | inconclusive |
| All rows from day 0, including back-filled | R1 | next 1 h | 68% | 66700 | 1270 | 66.6% | 64.5–68.6% | 63–73% | PASS |
| All rows from day 0, including back-filled | R2 | next 1 h | 95% | 66700 | 1270 | 94.3% | 93.2–95.4% | 92–98% | PASS |
| All rows from day 0, including back-filled | R3 | next 24 h | 68% | 65500 | 1247 | 67.2% | 61.9–72.5% | 63–73% | inconclusive |
| All rows from day 0, including back-filled | R4 | next 24 h | 95% | 65500 | 1247 | 92.5% | 89.3–95.7% | 92–98% | inconclusive |
| Run-in (before day 0) | R1 | next 1 h | 68% | 14250 | 281 | 71.0% | 67.6–74.5% | 63–73% | inconclusive |
| Run-in (before day 0) | R2 | next 1 h | 95% | 14250 | 281 | 95.2% | 93.6–96.8% | 92–98% | PASS |
| Run-in (before day 0) | R3 | next 24 h | 68% | 14250 | 281 | 72.1% | – | 63–73% | too few data yet |
| Run-in (before day 0) | R4 | next 24 h | 95% | 14250 | 281 | 97.3% | – | 92–98% | too few data yet |

Coins furthest from the 68% claim on the 24-hour range (primary sample):

| Coin | Coverage | Forecasts |
|---|---|---|
| BTC | 55% | 1255 |
| TRX | 58% | 1255 |
| BNB | 59% | 1255 |
| ETH | 60% | 1255 |
| SOL | 61% | 1255 |
| SUI | 71% | 1255 |
| OP | 73% | 1255 |
| FIL | 73% | 1255 |
| TIA | 74% | 1255 |
| WLD | 75% | 1255 |

Information only, not investment advice.
