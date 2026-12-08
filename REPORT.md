# Live calibration of the board's typical-move ranges

Updated 2026-12-08 04:02 UTC. Rules and pass bands are fixed in [LIVE_TEST.md](https://github.com/sandordrpal/crypto-concordance-board/blob/main/research/LIVE_TEST.md) (R1-R4). Primary analysis: on-time forecasts from 2026-10-19; earlier rows are a run-in.

Coverage is the share of real moves that stayed inside the range. Confidence intervals (90%) are clustered by issue hour, because coins move together. PASS when the whole interval lies inside the band.

| Sample | Test | Horizon | Claimed | Forecasts | Issue hours | Coverage | 90% CI | Pass band | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| Primary (on time, from day 0) | R1 | next 1 h | 68% | 60600 | 1202 | 66.4% | 64.3–68.5% | 63–73% | PASS |
| Primary (on time, from day 0) | R2 | next 1 h | 95% | 60600 | 1202 | 94.1% | 93.0–95.3% | 92–98% | PASS |
| Primary (on time, from day 0) | R3 | next 24 h | 68% | 59450 | 1179 | 66.2% | 60.8–71.7% | 63–73% | inconclusive |
| Primary (on time, from day 0) | R4 | next 24 h | 95% | 59450 | 1179 | 92.1% | 88.7–95.5% | 92–98% | inconclusive |
| All rows from day 0, including back-filled | R1 | next 1 h | 68% | 63300 | 1204 | 66.4% | 64.3–68.5% | 63–73% | PASS |
| All rows from day 0, including back-filled | R2 | next 1 h | 95% | 63300 | 1204 | 94.1% | 93.0–95.3% | 92–98% | PASS |
| All rows from day 0, including back-filled | R3 | next 24 h | 68% | 62100 | 1181 | 66.2% | 60.7–71.7% | 63–73% | inconclusive |
| All rows from day 0, including back-filled | R4 | next 24 h | 95% | 62100 | 1181 | 92.1% | 88.7–95.5% | 92–98% | inconclusive |
| Run-in (before day 0) | R1 | next 1 h | 68% | 14250 | 281 | 71.0% | 67.6–74.5% | 63–73% | inconclusive |
| Run-in (before day 0) | R2 | next 1 h | 95% | 14250 | 281 | 95.2% | 93.6–96.8% | 92–98% | PASS |
| Run-in (before day 0) | R3 | next 24 h | 68% | 14250 | 281 | 72.1% | – | 63–73% | too few data yet |
| Run-in (before day 0) | R4 | next 24 h | 95% | 14250 | 281 | 97.3% | – | 92–98% | too few data yet |

Coins furthest from the 68% claim on the 24-hour range (primary sample):

| Coin | Coverage | Forecasts |
|---|---|---|
| BTC | 54% | 1189 |
| TRX | 56% | 1189 |
| BNB | 58% | 1189 |
| ETH | 60% | 1189 |
| SOL | 60% | 1189 |
| FIL | 72% | 1189 |
| OP | 72% | 1189 |
| TIA | 72% | 1189 |
| FET | 72% | 1189 |
| WLD | 73% | 1189 |

Information only, not investment advice.
