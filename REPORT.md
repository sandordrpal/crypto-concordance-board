# Live calibration of the board's typical-move ranges

Updated 2026-12-27 06:00 UTC. Rules and pass bands are fixed in [LIVE_TEST.md](https://github.com/sandordrpal/crypto-concordance-board/blob/main/research/LIVE_TEST.md) (R1-R4). Primary analysis: on-time forecasts from 2026-10-19; earlier rows are a run-in.

Coverage is the share of real moves that stayed inside the range. Confidence intervals (90%) are clustered by issue hour, because coins move together. PASS when the whole interval lies inside the band.

| Sample | Test | Horizon | Claimed | Forecasts | Issue hours | Coverage | 90% CI | Pass band | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| Primary (on time, from day 0) | R1 | next 1 h | 68% | 83700 | 1659 | 68.2% | 66.5–69.9% | 63–73% | PASS |
| Primary (on time, from day 0) | R2 | next 1 h | 95% | 83700 | 1659 | 95.0% | 94.2–95.9% | 92–98% | PASS |
| Primary (on time, from day 0) | R3 | next 24 h | 68% | 82500 | 1636 | 68.7% | 64.3–73.1% | 63–73% | inconclusive |
| Primary (on time, from day 0) | R4 | next 24 h | 95% | 82500 | 1636 | 93.9% | 91.4–96.4% | 92–98% | inconclusive |
| All rows from day 0, including back-filled | R1 | next 1 h | 68% | 87400 | 1662 | 68.2% | 66.5–69.9% | 63–73% | PASS |
| All rows from day 0, including back-filled | R2 | next 1 h | 95% | 87400 | 1662 | 95.0% | 94.2–95.9% | 92–98% | PASS |
| All rows from day 0, including back-filled | R3 | next 24 h | 68% | 86150 | 1639 | 68.7% | 64.3–73.0% | 63–73% | inconclusive |
| All rows from day 0, including back-filled | R4 | next 24 h | 95% | 86150 | 1639 | 93.9% | 91.4–96.4% | 92–98% | inconclusive |
| Run-in (before day 0) | R1 | next 1 h | 68% | 14250 | 281 | 71.0% | 67.6–74.5% | 63–73% | inconclusive |
| Run-in (before day 0) | R2 | next 1 h | 95% | 14250 | 281 | 95.2% | 93.6–96.8% | 92–98% | PASS |
| Run-in (before day 0) | R3 | next 24 h | 68% | 14250 | 281 | 72.1% | – | 63–73% | too few data yet |
| Run-in (before day 0) | R4 | next 24 h | 95% | 14250 | 281 | 97.3% | – | 92–98% | too few data yet |

Coins furthest from the 68% claim on the 24-hour range (primary sample):

| Coin | Coverage | Forecasts |
|---|---|---|
| BTC | 58% | 1650 |
| BNB | 63% | 1650 |
| ETH | 63% | 1650 |
| TRX | 64% | 1650 |
| ETC | 64% | 1650 |
| OP | 73% | 1650 |
| QNT | 73% | 1650 |
| INJ | 73% | 1650 |
| FIL | 73% | 1650 |
| TIA | 74% | 1650 |

Information only, not investment advice.
