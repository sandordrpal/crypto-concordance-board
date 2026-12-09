# Live calibration of the board's typical-move ranges

Updated 2026-12-09 13:02 UTC. Rules and pass bands are fixed in [LIVE_TEST.md](https://github.com/sandordrpal/crypto-concordance-board/blob/main/research/LIVE_TEST.md) (R1-R4). Primary analysis: on-time forecasts from 2026-10-19; earlier rows are a run-in.

Coverage is the share of real moves that stayed inside the range. Confidence intervals (90%) are clustered by issue hour, because coins move together. PASS when the whole interval lies inside the band.

| Sample | Test | Horizon | Claimed | Forecasts | Issue hours | Coverage | 90% CI | Pass band | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| Primary (on time, from day 0) | R1 | next 1 h | 68% | 62250 | 1235 | 66.7% | 64.6–68.8% | 63–73% | PASS |
| Primary (on time, from day 0) | R2 | next 1 h | 95% | 62250 | 1235 | 94.2% | 93.1–95.3% | 92–98% | PASS |
| Primary (on time, from day 0) | R3 | next 24 h | 68% | 61100 | 1212 | 66.8% | 61.4–72.2% | 63–73% | inconclusive |
| Primary (on time, from day 0) | R4 | next 24 h | 95% | 61100 | 1212 | 92.3% | 89.0–95.6% | 92–98% | inconclusive |
| All rows from day 0, including back-filled | R1 | next 1 h | 68% | 65000 | 1237 | 66.7% | 64.6–68.7% | 63–73% | PASS |
| All rows from day 0, including back-filled | R2 | next 1 h | 95% | 65000 | 1237 | 94.2% | 93.1–95.3% | 92–98% | PASS |
| All rows from day 0, including back-filled | R3 | next 24 h | 68% | 63800 | 1214 | 66.8% | 61.4–72.2% | 63–73% | inconclusive |
| All rows from day 0, including back-filled | R4 | next 24 h | 95% | 63800 | 1214 | 92.3% | 89.0–95.6% | 92–98% | inconclusive |
| Run-in (before day 0) | R1 | next 1 h | 68% | 14250 | 281 | 71.0% | 67.6–74.5% | 63–73% | inconclusive |
| Run-in (before day 0) | R2 | next 1 h | 95% | 14250 | 281 | 95.2% | 93.6–96.8% | 92–98% | PASS |
| Run-in (before day 0) | R3 | next 24 h | 68% | 14250 | 281 | 72.1% | – | 63–73% | too few data yet |
| Run-in (before day 0) | R4 | next 24 h | 95% | 14250 | 281 | 97.3% | – | 92–98% | too few data yet |

Coins furthest from the 68% claim on the 24-hour range (primary sample):

| Coin | Coverage | Forecasts |
|---|---|---|
| BTC | 56% | 1222 |
| TRX | 57% | 1222 |
| BNB | 59% | 1222 |
| ETH | 61% | 1222 |
| SOL | 61% | 1222 |
| FET | 72% | 1222 |
| OP | 72% | 1222 |
| FIL | 72% | 1222 |
| TIA | 73% | 1222 |
| WLD | 74% | 1222 |

Information only, not investment advice.
