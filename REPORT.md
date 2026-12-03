# Live calibration of the board's typical-move ranges

Updated 2026-12-03 00:02 UTC. Rules and pass bands are fixed in [LIVE_TEST.md](https://github.com/sandordrpal/crypto-concordance-board/blob/main/research/LIVE_TEST.md) (R1-R4). Primary analysis: on-time forecasts from 2026-10-19; earlier rows are a run-in.

Coverage is the share of real moves that stayed inside the range. Confidence intervals (90%) are clustered by issue hour, because coins move together. PASS when the whole interval lies inside the band.

| Sample | Test | Horizon | Claimed | Forecasts | Issue hours | Coverage | 90% CI | Pass band | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| Primary (on time, from day 0) | R1 | next 1 h | 68% | 54400 | 1078 | 68.7% | 66.6–70.7% | 63–73% | PASS |
| Primary (on time, from day 0) | R2 | next 1 h | 95% | 54400 | 1078 | 95.2% | 94.3–96.2% | 92–98% | PASS |
| Primary (on time, from day 0) | R3 | next 24 h | 68% | 53250 | 1055 | 69.5% | 64.2–74.9% | 63–73% | inconclusive |
| Primary (on time, from day 0) | R4 | next 24 h | 95% | 53250 | 1055 | 94.5% | 92.0–97.0% | 92–98% | PASS |
| All rows from day 0, including back-filled | R1 | next 1 h | 68% | 56800 | 1080 | 68.7% | 66.6–70.7% | 63–73% | PASS |
| All rows from day 0, including back-filled | R2 | next 1 h | 95% | 56800 | 1080 | 95.2% | 94.3–96.2% | 92–98% | PASS |
| All rows from day 0, including back-filled | R3 | next 24 h | 68% | 55650 | 1057 | 69.5% | 64.2–74.8% | 63–73% | inconclusive |
| All rows from day 0, including back-filled | R4 | next 24 h | 95% | 55650 | 1057 | 94.5% | 92.0–97.0% | 92–98% | PASS |
| Run-in (before day 0) | R1 | next 1 h | 68% | 14250 | 281 | 71.0% | 67.6–74.5% | 63–73% | inconclusive |
| Run-in (before day 0) | R2 | next 1 h | 95% | 14250 | 281 | 95.2% | 93.6–96.8% | 92–98% | PASS |
| Run-in (before day 0) | R3 | next 24 h | 68% | 14250 | 281 | 72.1% | – | 63–73% | too few data yet |
| Run-in (before day 0) | R4 | next 24 h | 95% | 14250 | 281 | 97.3% | – | 92–98% | too few data yet |

Coins furthest from the 68% claim on the 24-hour range (primary sample):

| Coin | Coverage | Forecasts |
|---|---|---|
| BTC | 58% | 1065 |
| TRX | 59% | 1065 |
| BNB | 62% | 1065 |
| ETH | 62% | 1065 |
| SOL | 64% | 1065 |
| FET | 74% | 1065 |
| OP | 74% | 1065 |
| FIL | 75% | 1065 |
| TIA | 77% | 1065 |
| WLD | 77% | 1065 |

Information only, not investment advice.
