# Live calibration of the board's typical-move ranges

Updated 2026-12-02 06:02 UTC. Rules and pass bands are fixed in [LIVE_TEST.md](https://github.com/sandordrpal/crypto-concordance-board/blob/main/research/LIVE_TEST.md) (R1-R4). Primary analysis: on-time forecasts from 2026-10-19; earlier rows are a run-in.

Coverage is the share of real moves that stayed inside the range. Confidence intervals (90%) are clustered by issue hour, because coins move together. PASS when the whole interval lies inside the band.

| Sample | Test | Horizon | Claimed | Forecasts | Issue hours | Coverage | 90% CI | Pass band | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| Primary (on time, from day 0) | R1 | next 1 h | 68% | 53500 | 1060 | 68.6% | 66.5–70.6% | 63–73% | PASS |
| Primary (on time, from day 0) | R2 | next 1 h | 95% | 53500 | 1060 | 95.2% | 94.2–96.1% | 92–98% | PASS |
| Primary (on time, from day 0) | R3 | next 24 h | 68% | 52350 | 1037 | 69.2% | 63.8–74.6% | 63–73% | inconclusive |
| Primary (on time, from day 0) | R4 | next 24 h | 95% | 52350 | 1037 | 94.4% | 91.9–97.0% | 92–98% | inconclusive |
| All rows from day 0, including back-filled | R1 | next 1 h | 68% | 55900 | 1062 | 68.5% | 66.5–70.6% | 63–73% | PASS |
| All rows from day 0, including back-filled | R2 | next 1 h | 95% | 55900 | 1062 | 95.2% | 94.2–96.1% | 92–98% | PASS |
| All rows from day 0, including back-filled | R3 | next 24 h | 68% | 54700 | 1039 | 69.1% | 63.7–74.5% | 63–73% | inconclusive |
| All rows from day 0, including back-filled | R4 | next 24 h | 95% | 54700 | 1039 | 94.4% | 91.9–97.0% | 92–98% | inconclusive |
| Run-in (before day 0) | R1 | next 1 h | 68% | 14250 | 281 | 71.0% | 67.6–74.5% | 63–73% | inconclusive |
| Run-in (before day 0) | R2 | next 1 h | 95% | 14250 | 281 | 95.2% | 93.6–96.8% | 92–98% | PASS |
| Run-in (before day 0) | R3 | next 24 h | 68% | 14250 | 281 | 72.1% | – | 63–73% | too few data yet |
| Run-in (before day 0) | R4 | next 24 h | 95% | 14250 | 281 | 97.3% | – | 92–98% | too few data yet |

Coins furthest from the 68% claim on the 24-hour range (primary sample):

| Coin | Coverage | Forecasts |
|---|---|---|
| BTC | 57% | 1047 |
| TRX | 59% | 1047 |
| BNB | 61% | 1047 |
| ETH | 62% | 1047 |
| SOL | 63% | 1047 |
| FET | 74% | 1047 |
| OP | 74% | 1047 |
| FIL | 75% | 1047 |
| TIA | 76% | 1047 |
| WLD | 77% | 1047 |

Information only, not investment advice.
