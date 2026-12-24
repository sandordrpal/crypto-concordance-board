# Live calibration of the board's typical-move ranges

Updated 2026-12-24 01:03 UTC. Rules and pass bands are fixed in [LIVE_TEST.md](https://github.com/sandordrpal/crypto-concordance-board/blob/main/research/LIVE_TEST.md) (R1-R4). Primary analysis: on-time forecasts from 2026-10-19; earlier rows are a run-in.

Coverage is the share of real moves that stayed inside the range. Confidence intervals (90%) are clustered by issue hour, because coins move together. PASS when the whole interval lies inside the band.

| Sample | Test | Horizon | Claimed | Forecasts | Issue hours | Coverage | 90% CI | Pass band | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| Primary (on time, from day 0) | R1 | next 1 h | 68% | 79750 | 1582 | 67.6% | 65.8–69.4% | 63–73% | PASS |
| Primary (on time, from day 0) | R2 | next 1 h | 95% | 79750 | 1582 | 94.8% | 93.9–95.7% | 92–98% | PASS |
| Primary (on time, from day 0) | R3 | next 24 h | 68% | 78550 | 1559 | 67.9% | 63.4–72.4% | 63–73% | PASS |
| Primary (on time, from day 0) | R4 | next 24 h | 95% | 78550 | 1559 | 93.6% | 91.0–96.3% | 92–98% | inconclusive |
| All rows from day 0, including back-filled | R1 | next 1 h | 68% | 83300 | 1585 | 67.6% | 65.8–69.4% | 63–73% | PASS |
| All rows from day 0, including back-filled | R2 | next 1 h | 95% | 83300 | 1585 | 94.8% | 93.9–95.7% | 92–98% | PASS |
| All rows from day 0, including back-filled | R3 | next 24 h | 68% | 82050 | 1562 | 67.9% | 63.4–72.4% | 63–73% | PASS |
| All rows from day 0, including back-filled | R4 | next 24 h | 95% | 82050 | 1562 | 93.6% | 91.0–96.2% | 92–98% | inconclusive |
| Run-in (before day 0) | R1 | next 1 h | 68% | 14250 | 281 | 71.0% | 67.6–74.5% | 63–73% | inconclusive |
| Run-in (before day 0) | R2 | next 1 h | 95% | 14250 | 281 | 95.2% | 93.6–96.8% | 92–98% | PASS |
| Run-in (before day 0) | R3 | next 24 h | 68% | 14250 | 281 | 72.1% | – | 63–73% | too few data yet |
| Run-in (before day 0) | R4 | next 24 h | 95% | 14250 | 281 | 97.3% | – | 92–98% | too few data yet |

Coins furthest from the 68% claim on the 24-hour range (primary sample):

| Coin | Coverage | Forecasts |
|---|---|---|
| BTC | 58% | 1571 |
| ETH | 62% | 1571 |
| BNB | 62% | 1571 |
| TRX | 62% | 1571 |
| ALGO | 63% | 1571 |
| QNT | 72% | 1571 |
| FIL | 72% | 1571 |
| OP | 72% | 1571 |
| INJ | 73% | 1571 |
| TIA | 73% | 1571 |

Information only, not investment advice.
