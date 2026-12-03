# Live calibration of the board's typical-move ranges

Updated 2026-12-03 07:03 UTC. Rules and pass bands are fixed in [LIVE_TEST.md](https://github.com/sandordrpal/crypto-concordance-board/blob/main/research/LIVE_TEST.md) (R1-R4). Primary analysis: on-time forecasts from 2026-10-19; earlier rows are a run-in.

Coverage is the share of real moves that stayed inside the range. Confidence intervals (90%) are clustered by issue hour, because coins move together. PASS when the whole interval lies inside the band.

| Sample | Test | Horizon | Claimed | Forecasts | Issue hours | Coverage | 90% CI | Pass band | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| Primary (on time, from day 0) | R1 | next 1 h | 68% | 54750 | 1085 | 68.6% | 66.6–70.7% | 63–73% | PASS |
| Primary (on time, from day 0) | R2 | next 1 h | 95% | 54750 | 1085 | 95.2% | 94.2–96.1% | 92–98% | PASS |
| Primary (on time, from day 0) | R3 | next 24 h | 68% | 53600 | 1062 | 69.6% | 64.3–74.9% | 63–73% | inconclusive |
| Primary (on time, from day 0) | R4 | next 24 h | 95% | 53600 | 1062 | 94.6% | 92.1–97.1% | 92–98% | PASS |
| All rows from day 0, including back-filled | R1 | next 1 h | 68% | 57200 | 1087 | 68.6% | 66.6–70.6% | 63–73% | PASS |
| All rows from day 0, including back-filled | R2 | next 1 h | 95% | 57200 | 1087 | 95.2% | 94.2–96.1% | 92–98% | PASS |
| All rows from day 0, including back-filled | R3 | next 24 h | 68% | 56000 | 1064 | 69.6% | 64.2–74.9% | 63–73% | inconclusive |
| All rows from day 0, including back-filled | R4 | next 24 h | 95% | 56000 | 1064 | 94.6% | 92.1–97.0% | 92–98% | PASS |
| Run-in (before day 0) | R1 | next 1 h | 68% | 14250 | 281 | 71.0% | 67.6–74.5% | 63–73% | inconclusive |
| Run-in (before day 0) | R2 | next 1 h | 95% | 14250 | 281 | 95.2% | 93.6–96.8% | 92–98% | PASS |
| Run-in (before day 0) | R3 | next 24 h | 68% | 14250 | 281 | 72.1% | – | 63–73% | too few data yet |
| Run-in (before day 0) | R4 | next 24 h | 95% | 14250 | 281 | 97.3% | – | 92–98% | too few data yet |

Coins furthest from the 68% claim on the 24-hour range (primary sample):

| Coin | Coverage | Forecasts |
|---|---|---|
| BTC | 58% | 1072 |
| TRX | 60% | 1072 |
| BNB | 62% | 1072 |
| ETH | 62% | 1072 |
| SOL | 64% | 1072 |
| FET | 74% | 1072 |
| OP | 74% | 1072 |
| FIL | 75% | 1072 |
| TIA | 77% | 1072 |
| WLD | 77% | 1072 |

Information only, not investment advice.
