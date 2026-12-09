# Live calibration of the board's typical-move ranges

Updated 2026-12-09 10:02 UTC. Rules and pass bands are fixed in [LIVE_TEST.md](https://github.com/sandordrpal/crypto-concordance-board/blob/main/research/LIVE_TEST.md) (R1-R4). Primary analysis: on-time forecasts from 2026-10-19; earlier rows are a run-in.

Coverage is the share of real moves that stayed inside the range. Confidence intervals (90%) are clustered by issue hour, because coins move together. PASS when the whole interval lies inside the band.

| Sample | Test | Horizon | Claimed | Forecasts | Issue hours | Coverage | 90% CI | Pass band | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| Primary (on time, from day 0) | R1 | next 1 h | 68% | 62100 | 1232 | 66.7% | 64.6–68.8% | 63–73% | PASS |
| Primary (on time, from day 0) | R2 | next 1 h | 95% | 62100 | 1232 | 94.2% | 93.1–95.4% | 92–98% | PASS |
| Primary (on time, from day 0) | R3 | next 24 h | 68% | 60950 | 1209 | 66.8% | 61.4–72.2% | 63–73% | inconclusive |
| Primary (on time, from day 0) | R4 | next 24 h | 95% | 60950 | 1209 | 92.2% | 88.9–95.6% | 92–98% | inconclusive |
| All rows from day 0, including back-filled | R1 | next 1 h | 68% | 64850 | 1234 | 66.7% | 64.6–68.8% | 63–73% | PASS |
| All rows from day 0, including back-filled | R2 | next 1 h | 95% | 64850 | 1234 | 94.3% | 93.1–95.4% | 92–98% | PASS |
| All rows from day 0, including back-filled | R3 | next 24 h | 68% | 63650 | 1211 | 66.8% | 61.4–72.2% | 63–73% | inconclusive |
| All rows from day 0, including back-filled | R4 | next 24 h | 95% | 63650 | 1211 | 92.3% | 89.0–95.5% | 92–98% | inconclusive |
| Run-in (before day 0) | R1 | next 1 h | 68% | 14250 | 281 | 71.0% | 67.6–74.5% | 63–73% | inconclusive |
| Run-in (before day 0) | R2 | next 1 h | 95% | 14250 | 281 | 95.2% | 93.6–96.8% | 92–98% | PASS |
| Run-in (before day 0) | R3 | next 24 h | 68% | 14250 | 281 | 72.1% | – | 63–73% | too few data yet |
| Run-in (before day 0) | R4 | next 24 h | 95% | 14250 | 281 | 97.3% | – | 92–98% | too few data yet |

Coins furthest from the 68% claim on the 24-hour range (primary sample):

| Coin | Coverage | Forecasts |
|---|---|---|
| BTC | 56% | 1219 |
| TRX | 57% | 1219 |
| BNB | 58% | 1219 |
| ETH | 60% | 1219 |
| SOL | 61% | 1219 |
| FET | 72% | 1219 |
| FIL | 72% | 1219 |
| OP | 73% | 1219 |
| TIA | 73% | 1219 |
| WLD | 74% | 1219 |

Information only, not investment advice.
