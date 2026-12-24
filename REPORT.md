# Live calibration of the board's typical-move ranges

Updated 2026-12-24 08:03 UTC. Rules and pass bands are fixed in [LIVE_TEST.md](https://github.com/sandordrpal/crypto-concordance-board/blob/main/research/LIVE_TEST.md) (R1-R4). Primary analysis: on-time forecasts from 2026-10-19; earlier rows are a run-in.

Coverage is the share of real moves that stayed inside the range. Confidence intervals (90%) are clustered by issue hour, because coins move together. PASS when the whole interval lies inside the band.

| Sample | Test | Horizon | Claimed | Forecasts | Issue hours | Coverage | 90% CI | Pass band | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| Primary (on time, from day 0) | R1 | next 1 h | 68% | 80100 | 1589 | 67.7% | 65.9–69.4% | 63–73% | PASS |
| Primary (on time, from day 0) | R2 | next 1 h | 95% | 80100 | 1589 | 94.8% | 93.9–95.7% | 92–98% | PASS |
| Primary (on time, from day 0) | R3 | next 24 h | 68% | 78900 | 1566 | 68.0% | 63.5–72.5% | 63–73% | PASS |
| Primary (on time, from day 0) | R4 | next 24 h | 95% | 78900 | 1566 | 93.7% | 91.0–96.3% | 92–98% | inconclusive |
| All rows from day 0, including back-filled | R1 | next 1 h | 68% | 83650 | 1592 | 67.7% | 65.9–69.4% | 63–73% | PASS |
| All rows from day 0, including back-filled | R2 | next 1 h | 95% | 83650 | 1592 | 94.9% | 94.0–95.8% | 92–98% | PASS |
| All rows from day 0, including back-filled | R3 | next 24 h | 68% | 82400 | 1569 | 68.0% | 63.5–72.5% | 63–73% | PASS |
| All rows from day 0, including back-filled | R4 | next 24 h | 95% | 82400 | 1569 | 93.7% | 91.0–96.3% | 92–98% | inconclusive |
| Run-in (before day 0) | R1 | next 1 h | 68% | 14250 | 281 | 71.0% | 67.6–74.5% | 63–73% | inconclusive |
| Run-in (before day 0) | R2 | next 1 h | 95% | 14250 | 281 | 95.2% | 93.6–96.8% | 92–98% | PASS |
| Run-in (before day 0) | R3 | next 24 h | 68% | 14250 | 281 | 72.1% | – | 63–73% | too few data yet |
| Run-in (before day 0) | R4 | next 24 h | 95% | 14250 | 281 | 97.3% | – | 92–98% | too few data yet |

Coins furthest from the 68% claim on the 24-hour range (primary sample):

| Coin | Coverage | Forecasts |
|---|---|---|
| BTC | 58% | 1578 |
| ETH | 62% | 1578 |
| BNB | 62% | 1578 |
| TRX | 62% | 1578 |
| ALGO | 63% | 1578 |
| QNT | 72% | 1578 |
| OP | 72% | 1578 |
| FIL | 72% | 1578 |
| INJ | 73% | 1578 |
| TIA | 73% | 1578 |

Information only, not investment advice.
