# Live calibration of the board's typical-move ranges

Updated 2026-12-20 17:03 UTC. Rules and pass bands are fixed in [LIVE_TEST.md](https://github.com/sandordrpal/crypto-concordance-board/blob/main/research/LIVE_TEST.md) (R1-R4). Primary analysis: on-time forecasts from 2026-10-19; earlier rows are a run-in.

Coverage is the share of real moves that stayed inside the range. Confidence intervals (90%) are clustered by issue hour, because coins move together. PASS when the whole interval lies inside the band.

| Sample | Test | Horizon | Claimed | Forecasts | Issue hours | Coverage | 90% CI | Pass band | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| Primary (on time, from day 0) | R1 | next 1 h | 68% | 75650 | 1502 | 67.5% | 65.7–69.4% | 63–73% | PASS |
| Primary (on time, from day 0) | R2 | next 1 h | 95% | 75650 | 1502 | 94.8% | 93.8–95.7% | 92–98% | PASS |
| Primary (on time, from day 0) | R3 | next 24 h | 68% | 74500 | 1479 | 67.9% | 63.2–72.6% | 63–73% | PASS |
| Primary (on time, from day 0) | R4 | next 24 h | 95% | 74500 | 1479 | 93.4% | 90.6–96.1% | 92–98% | inconclusive |
| All rows from day 0, including back-filled | R1 | next 1 h | 68% | 79000 | 1505 | 67.5% | 65.7–69.4% | 63–73% | PASS |
| All rows from day 0, including back-filled | R2 | next 1 h | 95% | 79000 | 1505 | 94.8% | 93.8–95.7% | 92–98% | PASS |
| All rows from day 0, including back-filled | R3 | next 24 h | 68% | 77800 | 1482 | 67.9% | 63.1–72.6% | 63–73% | PASS |
| All rows from day 0, including back-filled | R4 | next 24 h | 95% | 77800 | 1482 | 93.4% | 90.6–96.1% | 92–98% | inconclusive |
| Run-in (before day 0) | R1 | next 1 h | 68% | 14250 | 281 | 71.0% | 67.6–74.5% | 63–73% | inconclusive |
| Run-in (before day 0) | R2 | next 1 h | 95% | 14250 | 281 | 95.2% | 93.6–96.8% | 92–98% | PASS |
| Run-in (before day 0) | R3 | next 24 h | 68% | 14250 | 281 | 72.1% | – | 63–73% | too few data yet |
| Run-in (before day 0) | R4 | next 24 h | 95% | 14250 | 281 | 97.3% | – | 92–98% | too few data yet |

Coins furthest from the 68% claim on the 24-hour range (primary sample):

| Coin | Coverage | Forecasts |
|---|---|---|
| BTC | 57% | 1490 |
| BNB | 61% | 1490 |
| ETH | 62% | 1490 |
| TRX | 62% | 1490 |
| ETC | 62% | 1490 |
| WLD | 72% | 1490 |
| INJ | 72% | 1490 |
| DOT | 72% | 1490 |
| OP | 73% | 1490 |
| TIA | 74% | 1490 |

Information only, not investment advice.
