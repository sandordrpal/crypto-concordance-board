# Live calibration of the board's typical-move ranges

Updated 2026-12-08 12:03 UTC. Rules and pass bands are fixed in [LIVE_TEST.md](https://github.com/sandordrpal/crypto-concordance-board/blob/main/research/LIVE_TEST.md) (R1-R4). Primary analysis: on-time forecasts from 2026-10-19; earlier rows are a run-in.

Coverage is the share of real moves that stayed inside the range. Confidence intervals (90%) are clustered by issue hour, because coins move together. PASS when the whole interval lies inside the band.

| Sample | Test | Horizon | Claimed | Forecasts | Issue hours | Coverage | 90% CI | Pass band | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| Primary (on time, from day 0) | R1 | next 1 h | 68% | 61000 | 1210 | 66.6% | 64.4–68.7% | 63–73% | PASS |
| Primary (on time, from day 0) | R2 | next 1 h | 95% | 61000 | 1210 | 94.2% | 93.0–95.3% | 92–98% | PASS |
| Primary (on time, from day 0) | R3 | next 24 h | 68% | 59850 | 1187 | 66.4% | 60.9–71.9% | 63–73% | inconclusive |
| Primary (on time, from day 0) | R4 | next 24 h | 95% | 59850 | 1187 | 92.1% | 88.8–95.5% | 92–98% | inconclusive |
| All rows from day 0, including back-filled | R1 | next 1 h | 68% | 63700 | 1212 | 66.5% | 64.4–68.7% | 63–73% | PASS |
| All rows from day 0, including back-filled | R2 | next 1 h | 95% | 63700 | 1212 | 94.2% | 93.0–95.3% | 92–98% | PASS |
| All rows from day 0, including back-filled | R3 | next 24 h | 68% | 62500 | 1189 | 66.4% | 60.9–71.8% | 63–73% | inconclusive |
| All rows from day 0, including back-filled | R4 | next 24 h | 95% | 62500 | 1189 | 92.1% | 88.8–95.5% | 92–98% | inconclusive |
| Run-in (before day 0) | R1 | next 1 h | 68% | 14250 | 281 | 71.0% | 67.6–74.5% | 63–73% | inconclusive |
| Run-in (before day 0) | R2 | next 1 h | 95% | 14250 | 281 | 95.2% | 93.6–96.8% | 92–98% | PASS |
| Run-in (before day 0) | R3 | next 24 h | 68% | 14250 | 281 | 72.1% | – | 63–73% | too few data yet |
| Run-in (before day 0) | R4 | next 24 h | 95% | 14250 | 281 | 97.3% | – | 92–98% | too few data yet |

Coins furthest from the 68% claim on the 24-hour range (primary sample):

| Coin | Coverage | Forecasts |
|---|---|---|
| BTC | 55% | 1197 |
| TRX | 56% | 1197 |
| BNB | 58% | 1197 |
| ETH | 60% | 1197 |
| SOL | 60% | 1197 |
| FET | 72% | 1197 |
| FIL | 72% | 1197 |
| OP | 72% | 1197 |
| TIA | 72% | 1197 |
| WLD | 73% | 1197 |

Information only, not investment advice.
