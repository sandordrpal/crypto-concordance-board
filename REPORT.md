# Live calibration of the board's typical-move ranges

Updated 2026-12-17 02:02 UTC. Rules and pass bands are fixed in [LIVE_TEST.md](https://github.com/sandordrpal/crypto-concordance-board/blob/main/research/LIVE_TEST.md) (R1-R4). Primary analysis: on-time forecasts from 2026-10-19; earlier rows are a run-in.

Coverage is the share of real moves that stayed inside the range. Confidence intervals (90%) are clustered by issue hour, because coins move together. PASS when the whole interval lies inside the band.

| Sample | Test | Horizon | Claimed | Forecasts | Issue hours | Coverage | 90% CI | Pass band | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| Primary (on time, from day 0) | R1 | next 1 h | 68% | 71350 | 1416 | 67.3% | 65.4–69.2% | 63–73% | PASS |
| Primary (on time, from day 0) | R2 | next 1 h | 95% | 71350 | 1416 | 94.7% | 93.7–95.7% | 92–98% | PASS |
| Primary (on time, from day 0) | R3 | next 24 h | 68% | 70150 | 1393 | 68.4% | 63.5–73.3% | 63–73% | inconclusive |
| Primary (on time, from day 0) | R4 | next 24 h | 95% | 70150 | 1393 | 93.2% | 90.3–96.2% | 92–98% | inconclusive |
| All rows from day 0, including back-filled | R1 | next 1 h | 68% | 74500 | 1418 | 67.3% | 65.4–69.2% | 63–73% | PASS |
| All rows from day 0, including back-filled | R2 | next 1 h | 95% | 74500 | 1418 | 94.7% | 93.7–95.7% | 92–98% | PASS |
| All rows from day 0, including back-filled | R3 | next 24 h | 68% | 73250 | 1395 | 68.4% | 63.5–73.3% | 63–73% | inconclusive |
| All rows from day 0, including back-filled | R4 | next 24 h | 95% | 73250 | 1395 | 93.2% | 90.3–96.2% | 92–98% | inconclusive |
| Run-in (before day 0) | R1 | next 1 h | 68% | 14250 | 281 | 71.0% | 67.6–74.5% | 63–73% | inconclusive |
| Run-in (before day 0) | R2 | next 1 h | 95% | 14250 | 281 | 95.2% | 93.6–96.8% | 92–98% | PASS |
| Run-in (before day 0) | R3 | next 24 h | 68% | 14250 | 281 | 72.1% | – | 63–73% | too few data yet |
| Run-in (before day 0) | R4 | next 24 h | 95% | 14250 | 281 | 97.3% | – | 92–98% | too few data yet |

Coins furthest from the 68% claim on the 24-hour range (primary sample):

| Coin | Coverage | Forecasts |
|---|---|---|
| BTC | 56% | 1403 |
| TRX | 60% | 1403 |
| BNB | 61% | 1403 |
| ETH | 62% | 1403 |
| ETC | 63% | 1403 |
| LDO | 72% | 1403 |
| OP | 73% | 1403 |
| FIL | 73% | 1403 |
| WLD | 74% | 1403 |
| TIA | 75% | 1403 |

Information only, not investment advice.
