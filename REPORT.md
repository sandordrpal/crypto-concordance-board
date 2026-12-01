# Live calibration of the board's typical-move ranges

Updated 2026-12-01 16:03 UTC. Rules and pass bands are fixed in [LIVE_TEST.md](https://github.com/sandordrpal/crypto-concordance-board/blob/main/research/LIVE_TEST.md) (R1-R4). Primary analysis: on-time forecasts from 2026-10-19; earlier rows are a run-in.

Coverage is the share of real moves that stayed inside the range. Confidence intervals (90%) are clustered by issue hour, because coins move together. PASS when the whole interval lies inside the band.

| Sample | Test | Horizon | Claimed | Forecasts | Issue hours | Coverage | 90% CI | Pass band | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| Primary (on time, from day 0) | R1 | next 1 h | 68% | 52800 | 1046 | 68.4% | 66.4–70.5% | 63–73% | PASS |
| Primary (on time, from day 0) | R2 | next 1 h | 95% | 52800 | 1046 | 95.1% | 94.1–96.1% | 92–98% | PASS |
| Primary (on time, from day 0) | R3 | next 24 h | 68% | 51650 | 1023 | 69.1% | 63.6–74.6% | 63–73% | inconclusive |
| Primary (on time, from day 0) | R4 | next 24 h | 95% | 51650 | 1023 | 94.4% | 91.8–96.9% | 92–98% | inconclusive |
| All rows from day 0, including back-filled | R1 | next 1 h | 68% | 55150 | 1048 | 68.4% | 66.3–70.5% | 63–73% | PASS |
| All rows from day 0, including back-filled | R2 | next 1 h | 95% | 55150 | 1048 | 95.1% | 94.1–96.1% | 92–98% | PASS |
| All rows from day 0, including back-filled | R3 | next 24 h | 68% | 53950 | 1025 | 69.1% | 63.6–74.5% | 63–73% | inconclusive |
| All rows from day 0, including back-filled | R4 | next 24 h | 95% | 53950 | 1025 | 94.4% | 91.8–96.9% | 92–98% | inconclusive |
| Run-in (before day 0) | R1 | next 1 h | 68% | 14250 | 281 | 71.0% | 67.6–74.5% | 63–73% | inconclusive |
| Run-in (before day 0) | R2 | next 1 h | 95% | 14250 | 281 | 95.2% | 93.6–96.8% | 92–98% | PASS |
| Run-in (before day 0) | R3 | next 24 h | 68% | 14250 | 281 | 72.1% | – | 63–73% | too few data yet |
| Run-in (before day 0) | R4 | next 24 h | 95% | 14250 | 281 | 97.3% | – | 92–98% | too few data yet |

Coins furthest from the 68% claim on the 24-hour range (primary sample):

| Coin | Coverage | Forecasts |
|---|---|---|
| BTC | 57% | 1033 |
| TRX | 59% | 1033 |
| BNB | 61% | 1033 |
| ETH | 61% | 1033 |
| SOL | 63% | 1033 |
| NEAR | 74% | 1033 |
| OP | 74% | 1033 |
| FIL | 75% | 1033 |
| TIA | 76% | 1033 |
| WLD | 77% | 1033 |

Information only, not investment advice.
