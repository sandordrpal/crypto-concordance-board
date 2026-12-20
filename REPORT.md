# Live calibration of the board's typical-move ranges

Updated 2026-12-20 21:03 UTC. Rules and pass bands are fixed in [LIVE_TEST.md](https://github.com/sandordrpal/crypto-concordance-board/blob/main/research/LIVE_TEST.md) (R1-R4). Primary analysis: on-time forecasts from 2026-10-19; earlier rows are a run-in.

Coverage is the share of real moves that stayed inside the range. Confidence intervals (90%) are clustered by issue hour, because coins move together. PASS when the whole interval lies inside the band.

| Sample | Test | Horizon | Claimed | Forecasts | Issue hours | Coverage | 90% CI | Pass band | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| Primary (on time, from day 0) | R1 | next 1 h | 68% | 75850 | 1506 | 67.6% | 65.8–69.4% | 63–73% | PASS |
| Primary (on time, from day 0) | R2 | next 1 h | 95% | 75850 | 1506 | 94.8% | 93.8–95.7% | 92–98% | PASS |
| Primary (on time, from day 0) | R3 | next 24 h | 68% | 74700 | 1483 | 68.0% | 63.2–72.7% | 63–73% | PASS |
| Primary (on time, from day 0) | R4 | next 24 h | 95% | 74700 | 1483 | 93.4% | 90.6–96.1% | 92–98% | inconclusive |
| All rows from day 0, including back-filled | R1 | next 1 h | 68% | 79200 | 1509 | 67.6% | 65.8–69.4% | 63–73% | PASS |
| All rows from day 0, including back-filled | R2 | next 1 h | 95% | 79200 | 1509 | 94.8% | 93.9–95.7% | 92–98% | PASS |
| All rows from day 0, including back-filled | R3 | next 24 h | 68% | 78000 | 1486 | 67.9% | 63.2–72.6% | 63–73% | PASS |
| All rows from day 0, including back-filled | R4 | next 24 h | 95% | 78000 | 1486 | 93.4% | 90.7–96.1% | 92–98% | inconclusive |
| Run-in (before day 0) | R1 | next 1 h | 68% | 14250 | 281 | 71.0% | 67.6–74.5% | 63–73% | inconclusive |
| Run-in (before day 0) | R2 | next 1 h | 95% | 14250 | 281 | 95.2% | 93.6–96.8% | 92–98% | PASS |
| Run-in (before day 0) | R3 | next 24 h | 68% | 14250 | 281 | 72.1% | – | 63–73% | too few data yet |
| Run-in (before day 0) | R4 | next 24 h | 95% | 14250 | 281 | 97.3% | – | 92–98% | too few data yet |

Coins furthest from the 68% claim on the 24-hour range (primary sample):

| Coin | Coverage | Forecasts |
|---|---|---|
| BTC | 57% | 1494 |
| BNB | 61% | 1494 |
| ETH | 62% | 1494 |
| TRX | 62% | 1494 |
| ETC | 63% | 1494 |
| QNT | 71% | 1494 |
| INJ | 72% | 1494 |
| DOT | 72% | 1494 |
| OP | 73% | 1494 |
| TIA | 74% | 1494 |

Information only, not investment advice.
