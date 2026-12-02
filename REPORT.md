# Live calibration of the board's typical-move ranges

Updated 2026-12-02 14:02 UTC. Rules and pass bands are fixed in [LIVE_TEST.md](https://github.com/sandordrpal/crypto-concordance-board/blob/main/research/LIVE_TEST.md) (R1-R4). Primary analysis: on-time forecasts from 2026-10-19; earlier rows are a run-in.

Coverage is the share of real moves that stayed inside the range. Confidence intervals (90%) are clustered by issue hour, because coins move together. PASS when the whole interval lies inside the band.

| Sample | Test | Horizon | Claimed | Forecasts | Issue hours | Coverage | 90% CI | Pass band | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| Primary (on time, from day 0) | R1 | next 1 h | 68% | 53900 | 1068 | 68.6% | 66.6–70.7% | 63–73% | PASS |
| Primary (on time, from day 0) | R2 | next 1 h | 95% | 53900 | 1068 | 95.2% | 94.2–96.1% | 92–98% | PASS |
| Primary (on time, from day 0) | R3 | next 24 h | 68% | 52750 | 1045 | 69.3% | 63.9–74.7% | 63–73% | inconclusive |
| Primary (on time, from day 0) | R4 | next 24 h | 95% | 52750 | 1045 | 94.5% | 92.0–97.0% | 92–98% | inconclusive |
| All rows from day 0, including back-filled | R1 | next 1 h | 68% | 56300 | 1070 | 68.6% | 66.6–70.7% | 63–73% | PASS |
| All rows from day 0, including back-filled | R2 | next 1 h | 95% | 56300 | 1070 | 95.2% | 94.3–96.1% | 92–98% | PASS |
| All rows from day 0, including back-filled | R3 | next 24 h | 68% | 55100 | 1047 | 69.3% | 63.9–74.6% | 63–73% | inconclusive |
| All rows from day 0, including back-filled | R4 | next 24 h | 95% | 55100 | 1047 | 94.5% | 92.0–97.0% | 92–98% | inconclusive |
| Run-in (before day 0) | R1 | next 1 h | 68% | 14250 | 281 | 71.0% | 67.6–74.5% | 63–73% | inconclusive |
| Run-in (before day 0) | R2 | next 1 h | 95% | 14250 | 281 | 95.2% | 93.6–96.8% | 92–98% | PASS |
| Run-in (before day 0) | R3 | next 24 h | 68% | 14250 | 281 | 72.1% | – | 63–73% | too few data yet |
| Run-in (before day 0) | R4 | next 24 h | 95% | 14250 | 281 | 97.3% | – | 92–98% | too few data yet |

Coins furthest from the 68% claim on the 24-hour range (primary sample):

| Coin | Coverage | Forecasts |
|---|---|---|
| BTC | 58% | 1055 |
| TRX | 59% | 1055 |
| BNB | 61% | 1055 |
| ETH | 62% | 1055 |
| SOL | 64% | 1055 |
| FET | 74% | 1055 |
| OP | 74% | 1055 |
| FIL | 75% | 1055 |
| TIA | 76% | 1055 |
| WLD | 77% | 1055 |

Information only, not investment advice.
