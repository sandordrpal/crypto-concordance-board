# Live calibration of the board's typical-move ranges

Updated 2026-12-18 03:03 UTC. Rules and pass bands are fixed in [LIVE_TEST.md](https://github.com/sandordrpal/crypto-concordance-board/blob/main/research/LIVE_TEST.md) (R1-R4). Primary analysis: on-time forecasts from 2026-10-19; earlier rows are a run-in.

Coverage is the share of real moves that stayed inside the range. Confidence intervals (90%) are clustered by issue hour, because coins move together. PASS when the whole interval lies inside the band.

| Sample | Test | Horizon | Claimed | Forecasts | Issue hours | Coverage | 90% CI | Pass band | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| Primary (on time, from day 0) | R1 | next 1 h | 68% | 72600 | 1441 | 67.2% | 65.3–69.1% | 63–73% | PASS |
| Primary (on time, from day 0) | R2 | next 1 h | 95% | 72600 | 1441 | 94.7% | 93.7–95.6% | 92–98% | PASS |
| Primary (on time, from day 0) | R3 | next 24 h | 68% | 71450 | 1418 | 67.8% | 62.9–72.7% | 63–73% | inconclusive |
| Primary (on time, from day 0) | R4 | next 24 h | 95% | 71450 | 1418 | 93.2% | 90.3–96.1% | 92–98% | inconclusive |
| All rows from day 0, including back-filled | R1 | next 1 h | 68% | 75800 | 1443 | 67.2% | 65.3–69.1% | 63–73% | PASS |
| All rows from day 0, including back-filled | R2 | next 1 h | 95% | 75800 | 1443 | 94.7% | 93.7–95.6% | 92–98% | PASS |
| All rows from day 0, including back-filled | R3 | next 24 h | 68% | 74600 | 1420 | 67.8% | 62.9–72.7% | 63–73% | inconclusive |
| All rows from day 0, including back-filled | R4 | next 24 h | 95% | 74600 | 1420 | 93.2% | 90.3–96.1% | 92–98% | inconclusive |
| Run-in (before day 0) | R1 | next 1 h | 68% | 14250 | 281 | 71.0% | 67.6–74.5% | 63–73% | inconclusive |
| Run-in (before day 0) | R2 | next 1 h | 95% | 14250 | 281 | 95.2% | 93.6–96.8% | 92–98% | PASS |
| Run-in (before day 0) | R3 | next 24 h | 68% | 14250 | 281 | 72.1% | – | 63–73% | too few data yet |
| Run-in (before day 0) | R4 | next 24 h | 95% | 14250 | 281 | 97.3% | – | 92–98% | too few data yet |

Coins furthest from the 68% claim on the 24-hour range (primary sample):

| Coin | Coverage | Forecasts |
|---|---|---|
| BTC | 56% | 1429 |
| TRX | 60% | 1429 |
| BNB | 61% | 1429 |
| ETH | 61% | 1429 |
| ETC | 62% | 1429 |
| INJ | 72% | 1429 |
| FIL | 72% | 1429 |
| OP | 73% | 1429 |
| WLD | 73% | 1429 |
| TIA | 74% | 1429 |

Information only, not investment advice.
