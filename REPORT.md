# Live calibration of the board's typical-move ranges

Updated 2026-12-15 20:02 UTC. Rules and pass bands are fixed in [LIVE_TEST.md](https://github.com/sandordrpal/crypto-concordance-board/blob/main/research/LIVE_TEST.md) (R1-R4). Primary analysis: on-time forecasts from 2026-10-19; earlier rows are a run-in.

Coverage is the share of real moves that stayed inside the range. Confidence intervals (90%) are clustered by issue hour, because coins move together. PASS when the whole interval lies inside the band.

| Sample | Test | Horizon | Claimed | Forecasts | Issue hours | Coverage | 90% CI | Pass band | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| Primary (on time, from day 0) | R1 | next 1 h | 68% | 69800 | 1386 | 67.4% | 65.5–69.3% | 63–73% | PASS |
| Primary (on time, from day 0) | R2 | next 1 h | 95% | 69800 | 1386 | 94.6% | 93.6–95.6% | 92–98% | PASS |
| Primary (on time, from day 0) | R3 | next 24 h | 68% | 68650 | 1363 | 68.1% | 63.1–73.2% | 63–73% | inconclusive |
| Primary (on time, from day 0) | R4 | next 24 h | 95% | 68650 | 1363 | 93.1% | 90.1–96.1% | 92–98% | inconclusive |
| All rows from day 0, including back-filled | R1 | next 1 h | 68% | 72850 | 1388 | 67.4% | 65.4–69.3% | 63–73% | PASS |
| All rows from day 0, including back-filled | R2 | next 1 h | 95% | 72850 | 1388 | 94.6% | 93.6–95.6% | 92–98% | PASS |
| All rows from day 0, including back-filled | R3 | next 24 h | 68% | 71650 | 1365 | 68.1% | 63.1–73.1% | 63–73% | inconclusive |
| All rows from day 0, including back-filled | R4 | next 24 h | 95% | 71650 | 1365 | 93.1% | 90.1–96.1% | 92–98% | inconclusive |
| Run-in (before day 0) | R1 | next 1 h | 68% | 14250 | 281 | 71.0% | 67.6–74.5% | 63–73% | inconclusive |
| Run-in (before day 0) | R2 | next 1 h | 95% | 14250 | 281 | 95.2% | 93.6–96.8% | 92–98% | PASS |
| Run-in (before day 0) | R3 | next 24 h | 68% | 14250 | 281 | 72.1% | – | 63–73% | too few data yet |
| Run-in (before day 0) | R4 | next 24 h | 95% | 14250 | 281 | 97.3% | – | 92–98% | too few data yet |

Coins furthest from the 68% claim on the 24-hour range (primary sample):

| Coin | Coverage | Forecasts |
|---|---|---|
| BTC | 56% | 1373 |
| TRX | 59% | 1373 |
| BNB | 61% | 1373 |
| ETH | 62% | 1373 |
| ETC | 62% | 1373 |
| LDO | 72% | 1373 |
| FIL | 73% | 1373 |
| OP | 74% | 1373 |
| WLD | 75% | 1373 |
| TIA | 75% | 1373 |

Information only, not investment advice.
