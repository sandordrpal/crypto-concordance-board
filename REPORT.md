# Live calibration of the board's typical-move ranges

Updated 2026-12-26 07:03 UTC. Rules and pass bands are fixed in [LIVE_TEST.md](https://github.com/sandordrpal/crypto-concordance-board/blob/main/research/LIVE_TEST.md) (R1-R4). Primary analysis: on-time forecasts from 2026-10-19; earlier rows are a run-in.

Coverage is the share of real moves that stayed inside the range. Confidence intervals (90%) are clustered by issue hour, because coins move together. PASS when the whole interval lies inside the band.

| Sample | Test | Horizon | Claimed | Forecasts | Issue hours | Coverage | 90% CI | Pass band | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| Primary (on time, from day 0) | R1 | next 1 h | 68% | 82500 | 1636 | 67.9% | 66.2–69.7% | 63–73% | PASS |
| Primary (on time, from day 0) | R2 | next 1 h | 95% | 82500 | 1636 | 95.0% | 94.1–95.8% | 92–98% | PASS |
| Primary (on time, from day 0) | R3 | next 24 h | 68% | 81350 | 1613 | 68.4% | 64.0–72.8% | 63–73% | PASS |
| Primary (on time, from day 0) | R4 | next 24 h | 95% | 81350 | 1613 | 93.8% | 91.3–96.4% | 92–98% | inconclusive |
| All rows from day 0, including back-filled | R1 | next 1 h | 68% | 86150 | 1639 | 67.9% | 66.2–69.7% | 63–73% | PASS |
| All rows from day 0, including back-filled | R2 | next 1 h | 95% | 86150 | 1639 | 95.0% | 94.1–95.8% | 92–98% | PASS |
| All rows from day 0, including back-filled | R3 | next 24 h | 68% | 84950 | 1616 | 68.4% | 64.0–72.8% | 63–73% | PASS |
| All rows from day 0, including back-filled | R4 | next 24 h | 95% | 84950 | 1616 | 93.8% | 91.3–96.4% | 92–98% | inconclusive |
| Run-in (before day 0) | R1 | next 1 h | 68% | 14250 | 281 | 71.0% | 67.6–74.5% | 63–73% | inconclusive |
| Run-in (before day 0) | R2 | next 1 h | 95% | 14250 | 281 | 95.2% | 93.6–96.8% | 92–98% | PASS |
| Run-in (before day 0) | R3 | next 24 h | 68% | 14250 | 281 | 72.1% | – | 63–73% | too few data yet |
| Run-in (before day 0) | R4 | next 24 h | 95% | 14250 | 281 | 97.3% | – | 92–98% | too few data yet |

Coins furthest from the 68% claim on the 24-hour range (primary sample):

| Coin | Coverage | Forecasts |
|---|---|---|
| BTC | 58% | 1627 |
| BNB | 62% | 1627 |
| ETH | 63% | 1627 |
| TRX | 63% | 1627 |
| ALGO | 64% | 1627 |
| OP | 72% | 1627 |
| QNT | 73% | 1627 |
| INJ | 73% | 1627 |
| FIL | 73% | 1627 |
| TIA | 74% | 1627 |

Information only, not investment advice.
