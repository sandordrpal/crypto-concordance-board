# Live calibration of the board's typical-move ranges

Updated 2026-12-21 06:03 UTC. Rules and pass bands are fixed in [LIVE_TEST.md](https://github.com/sandordrpal/crypto-concordance-board/blob/main/research/LIVE_TEST.md) (R1-R4). Primary analysis: on-time forecasts from 2026-10-19; earlier rows are a run-in.

Coverage is the share of real moves that stayed inside the range. Confidence intervals (90%) are clustered by issue hour, because coins move together. PASS when the whole interval lies inside the band.

| Sample | Test | Horizon | Claimed | Forecasts | Issue hours | Coverage | 90% CI | Pass band | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| Primary (on time, from day 0) | R1 | next 1 h | 68% | 76300 | 1515 | 67.5% | 65.7–69.4% | 63–73% | PASS |
| Primary (on time, from day 0) | R2 | next 1 h | 95% | 76300 | 1515 | 94.8% | 93.9–95.7% | 92–98% | PASS |
| Primary (on time, from day 0) | R3 | next 24 h | 68% | 75150 | 1492 | 68.0% | 63.3–72.7% | 63–73% | PASS |
| Primary (on time, from day 0) | R4 | next 24 h | 95% | 75150 | 1492 | 93.4% | 90.7–96.2% | 92–98% | inconclusive |
| All rows from day 0, including back-filled | R1 | next 1 h | 68% | 79700 | 1518 | 67.5% | 65.7–69.4% | 63–73% | PASS |
| All rows from day 0, including back-filled | R2 | next 1 h | 95% | 79700 | 1518 | 94.8% | 93.9–95.7% | 92–98% | PASS |
| All rows from day 0, including back-filled | R3 | next 24 h | 68% | 78500 | 1495 | 68.0% | 63.3–72.7% | 63–73% | PASS |
| All rows from day 0, including back-filled | R4 | next 24 h | 95% | 78500 | 1495 | 93.4% | 90.7–96.2% | 92–98% | inconclusive |
| Run-in (before day 0) | R1 | next 1 h | 68% | 14250 | 281 | 71.0% | 67.6–74.5% | 63–73% | inconclusive |
| Run-in (before day 0) | R2 | next 1 h | 95% | 14250 | 281 | 95.2% | 93.6–96.8% | 92–98% | PASS |
| Run-in (before day 0) | R3 | next 24 h | 68% | 14250 | 281 | 72.1% | – | 63–73% | too few data yet |
| Run-in (before day 0) | R4 | next 24 h | 95% | 14250 | 281 | 97.3% | – | 92–98% | too few data yet |

Coins furthest from the 68% claim on the 24-hour range (primary sample):

| Coin | Coverage | Forecasts |
|---|---|---|
| BTC | 57% | 1503 |
| BNB | 62% | 1503 |
| ETH | 62% | 1503 |
| TRX | 62% | 1503 |
| ETC | 63% | 1503 |
| INJ | 72% | 1503 |
| QNT | 72% | 1503 |
| DOT | 72% | 1503 |
| OP | 72% | 1503 |
| TIA | 74% | 1503 |

Information only, not investment advice.
