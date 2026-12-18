# Live calibration of the board's typical-move ranges

Updated 2026-12-18 22:03 UTC. Rules and pass bands are fixed in [LIVE_TEST.md](https://github.com/sandordrpal/crypto-concordance-board/blob/main/research/LIVE_TEST.md) (R1-R4). Primary analysis: on-time forecasts from 2026-10-19; earlier rows are a run-in.

Coverage is the share of real moves that stayed inside the range. Confidence intervals (90%) are clustered by issue hour, because coins move together. PASS when the whole interval lies inside the band.

| Sample | Test | Horizon | Claimed | Forecasts | Issue hours | Coverage | 90% CI | Pass band | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| Primary (on time, from day 0) | R1 | next 1 h | 68% | 73500 | 1459 | 67.3% | 65.4–69.2% | 63–73% | PASS |
| Primary (on time, from day 0) | R2 | next 1 h | 95% | 73500 | 1459 | 94.7% | 93.7–95.7% | 92–98% | PASS |
| Primary (on time, from day 0) | R3 | next 24 h | 68% | 72400 | 1437 | 68.1% | 63.2–72.9% | 63–73% | PASS |
| Primary (on time, from day 0) | R4 | next 24 h | 95% | 72400 | 1437 | 93.3% | 90.4–96.1% | 92–98% | inconclusive |
| All rows from day 0, including back-filled | R1 | next 1 h | 68% | 76750 | 1462 | 67.3% | 65.5–69.2% | 63–73% | PASS |
| All rows from day 0, including back-filled | R2 | next 1 h | 95% | 76750 | 1462 | 94.7% | 93.8–95.7% | 92–98% | PASS |
| All rows from day 0, including back-filled | R3 | next 24 h | 68% | 75550 | 1439 | 68.0% | 63.2–72.9% | 63–73% | PASS |
| All rows from day 0, including back-filled | R4 | next 24 h | 95% | 75550 | 1439 | 93.3% | 90.4–96.1% | 92–98% | inconclusive |
| Run-in (before day 0) | R1 | next 1 h | 68% | 14250 | 281 | 71.0% | 67.6–74.5% | 63–73% | inconclusive |
| Run-in (before day 0) | R2 | next 1 h | 95% | 14250 | 281 | 95.2% | 93.6–96.8% | 92–98% | PASS |
| Run-in (before day 0) | R3 | next 24 h | 68% | 14250 | 281 | 72.1% | – | 63–73% | too few data yet |
| Run-in (before day 0) | R4 | next 24 h | 95% | 14250 | 281 | 97.3% | – | 92–98% | too few data yet |

Coins furthest from the 68% claim on the 24-hour range (primary sample):

| Coin | Coverage | Forecasts |
|---|---|---|
| BTC | 57% | 1448 |
| TRX | 61% | 1448 |
| BNB | 61% | 1448 |
| ETH | 62% | 1448 |
| ALGO | 63% | 1448 |
| INJ | 72% | 1448 |
| FIL | 72% | 1448 |
| WLD | 73% | 1448 |
| OP | 73% | 1448 |
| TIA | 74% | 1448 |

Information only, not investment advice.
