# Live calibration of the board's typical-move ranges

Updated 2026-12-02 19:03 UTC. Rules and pass bands are fixed in [LIVE_TEST.md](https://github.com/sandordrpal/crypto-concordance-board/blob/main/research/LIVE_TEST.md) (R1-R4). Primary analysis: on-time forecasts from 2026-10-19; earlier rows are a run-in.

Coverage is the share of real moves that stayed inside the range. Confidence intervals (90%) are clustered by issue hour, because coins move together. PASS when the whole interval lies inside the band.

| Sample | Test | Horizon | Claimed | Forecasts | Issue hours | Coverage | 90% CI | Pass band | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| Primary (on time, from day 0) | R1 | next 1 h | 68% | 54150 | 1073 | 68.7% | 66.7–70.7% | 63–73% | PASS |
| Primary (on time, from day 0) | R2 | next 1 h | 95% | 54150 | 1073 | 95.2% | 94.3–96.2% | 92–98% | PASS |
| Primary (on time, from day 0) | R3 | next 24 h | 68% | 53000 | 1050 | 69.4% | 64.1–74.8% | 63–73% | inconclusive |
| Primary (on time, from day 0) | R4 | next 24 h | 95% | 53000 | 1050 | 94.5% | 92.0–97.0% | 92–98% | inconclusive |
| All rows from day 0, including back-filled | R1 | next 1 h | 68% | 56550 | 1075 | 68.7% | 66.6–70.7% | 63–73% | PASS |
| All rows from day 0, including back-filled | R2 | next 1 h | 95% | 56550 | 1075 | 95.2% | 94.3–96.2% | 92–98% | PASS |
| All rows from day 0, including back-filled | R3 | next 24 h | 68% | 55350 | 1052 | 69.4% | 64.0–74.7% | 63–73% | inconclusive |
| All rows from day 0, including back-filled | R4 | next 24 h | 95% | 55350 | 1052 | 94.5% | 92.0–97.0% | 92–98% | PASS |
| Run-in (before day 0) | R1 | next 1 h | 68% | 14250 | 281 | 71.0% | 67.6–74.5% | 63–73% | inconclusive |
| Run-in (before day 0) | R2 | next 1 h | 95% | 14250 | 281 | 95.2% | 93.6–96.8% | 92–98% | PASS |
| Run-in (before day 0) | R3 | next 24 h | 68% | 14250 | 281 | 72.1% | – | 63–73% | too few data yet |
| Run-in (before day 0) | R4 | next 24 h | 95% | 14250 | 281 | 97.3% | – | 92–98% | too few data yet |

Coins furthest from the 68% claim on the 24-hour range (primary sample):

| Coin | Coverage | Forecasts |
|---|---|---|
| BTC | 58% | 1060 |
| TRX | 59% | 1060 |
| BNB | 62% | 1060 |
| ETH | 62% | 1060 |
| SOL | 64% | 1060 |
| FET | 74% | 1060 |
| OP | 74% | 1060 |
| FIL | 75% | 1060 |
| TIA | 77% | 1060 |
| WLD | 77% | 1060 |

Information only, not investment advice.
