# Live calibration of the board's typical-move ranges

Updated 2026-12-06 05:02 UTC. Rules and pass bands are fixed in [LIVE_TEST.md](https://github.com/sandordrpal/crypto-concordance-board/blob/main/research/LIVE_TEST.md) (R1-R4). Primary analysis: on-time forecasts from 2026-10-19; earlier rows are a run-in.

Coverage is the share of real moves that stayed inside the range. Confidence intervals (90%) are clustered by issue hour, because coins move together. PASS when the whole interval lies inside the band.

| Sample | Test | Horizon | Claimed | Forecasts | Issue hours | Coverage | 90% CI | Pass band | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| Primary (on time, from day 0) | R1 | next 1 h | 68% | 58250 | 1155 | 66.6% | 64.4–68.8% | 63–73% | PASS |
| Primary (on time, from day 0) | R2 | next 1 h | 95% | 58250 | 1155 | 94.1% | 92.9–95.2% | 92–98% | PASS |
| Primary (on time, from day 0) | R3 | next 24 h | 68% | 57100 | 1132 | 67.0% | 61.4–72.5% | 63–73% | inconclusive |
| Primary (on time, from day 0) | R4 | next 24 h | 95% | 57100 | 1132 | 92.3% | 88.8–95.7% | 92–98% | inconclusive |
| All rows from day 0, including back-filled | R1 | next 1 h | 68% | 60850 | 1157 | 66.6% | 64.4–68.8% | 63–73% | PASS |
| All rows from day 0, including back-filled | R2 | next 1 h | 95% | 60850 | 1157 | 94.1% | 92.9–95.2% | 92–98% | PASS |
| All rows from day 0, including back-filled | R3 | next 24 h | 68% | 59650 | 1134 | 66.9% | 61.4–72.5% | 63–73% | inconclusive |
| All rows from day 0, including back-filled | R4 | next 24 h | 95% | 59650 | 1134 | 92.3% | 88.8–95.7% | 92–98% | inconclusive |
| Run-in (before day 0) | R1 | next 1 h | 68% | 14250 | 281 | 71.0% | 67.6–74.5% | 63–73% | inconclusive |
| Run-in (before day 0) | R2 | next 1 h | 95% | 14250 | 281 | 95.2% | 93.6–96.8% | 92–98% | PASS |
| Run-in (before day 0) | R3 | next 24 h | 68% | 14250 | 281 | 72.1% | – | 63–73% | too few data yet |
| Run-in (before day 0) | R4 | next 24 h | 95% | 14250 | 281 | 97.3% | – | 92–98% | too few data yet |

Coins furthest from the 68% claim on the 24-hour range (primary sample):

| Coin | Coverage | Forecasts |
|---|---|---|
| BTC | 55% | 1142 |
| TRX | 56% | 1142 |
| BNB | 59% | 1142 |
| ETH | 60% | 1142 |
| SOL | 61% | 1142 |
| FIL | 72% | 1142 |
| FET | 72% | 1142 |
| OP | 73% | 1142 |
| TIA | 73% | 1142 |
| WLD | 74% | 1142 |

Information only, not investment advice.
