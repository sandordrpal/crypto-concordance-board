# Live calibration of the board's typical-move ranges

Updated 2026-12-25 03:03 UTC. Rules and pass bands are fixed in [LIVE_TEST.md](https://github.com/sandordrpal/crypto-concordance-board/blob/main/research/LIVE_TEST.md) (R1-R4). Primary analysis: on-time forecasts from 2026-10-19; earlier rows are a run-in.

Coverage is the share of real moves that stayed inside the range. Confidence intervals (90%) are clustered by issue hour, because coins move together. PASS when the whole interval lies inside the band.

| Sample | Test | Horizon | Claimed | Forecasts | Issue hours | Coverage | 90% CI | Pass band | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| Primary (on time, from day 0) | R1 | next 1 h | 68% | 81100 | 1608 | 67.7% | 66.0–69.5% | 63–73% | PASS |
| Primary (on time, from day 0) | R2 | next 1 h | 95% | 81100 | 1608 | 94.9% | 94.0–95.8% | 92–98% | PASS |
| Primary (on time, from day 0) | R3 | next 24 h | 68% | 79900 | 1585 | 68.0% | 63.5–72.4% | 63–73% | PASS |
| Primary (on time, from day 0) | R4 | next 24 h | 95% | 79900 | 1585 | 93.7% | 91.1–96.3% | 92–98% | inconclusive |
| All rows from day 0, including back-filled | R1 | next 1 h | 68% | 84700 | 1611 | 67.7% | 66.0–69.5% | 63–73% | PASS |
| All rows from day 0, including back-filled | R2 | next 1 h | 95% | 84700 | 1611 | 94.9% | 94.0–95.8% | 92–98% | PASS |
| All rows from day 0, including back-filled | R3 | next 24 h | 68% | 83450 | 1588 | 68.0% | 63.5–72.4% | 63–73% | PASS |
| All rows from day 0, including back-filled | R4 | next 24 h | 95% | 83450 | 1588 | 93.7% | 91.1–96.3% | 92–98% | inconclusive |
| Run-in (before day 0) | R1 | next 1 h | 68% | 14250 | 281 | 71.0% | 67.6–74.5% | 63–73% | inconclusive |
| Run-in (before day 0) | R2 | next 1 h | 95% | 14250 | 281 | 95.2% | 93.6–96.8% | 92–98% | PASS |
| Run-in (before day 0) | R3 | next 24 h | 68% | 14250 | 281 | 72.1% | – | 63–73% | too few data yet |
| Run-in (before day 0) | R4 | next 24 h | 95% | 14250 | 281 | 97.3% | – | 92–98% | too few data yet |

Coins furthest from the 68% claim on the 24-hour range (primary sample):

| Coin | Coverage | Forecasts |
|---|---|---|
| BTC | 57% | 1598 |
| BNB | 62% | 1598 |
| ETH | 62% | 1598 |
| TRX | 63% | 1598 |
| ALGO | 63% | 1598 |
| OP | 72% | 1598 |
| QNT | 72% | 1598 |
| INJ | 72% | 1598 |
| FIL | 73% | 1598 |
| TIA | 73% | 1598 |

Information only, not investment advice.
