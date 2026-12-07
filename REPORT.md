# Live calibration of the board's typical-move ranges

Updated 2026-12-07 12:03 UTC. Rules and pass bands are fixed in [LIVE_TEST.md](https://github.com/sandordrpal/crypto-concordance-board/blob/main/research/LIVE_TEST.md) (R1-R4). Primary analysis: on-time forecasts from 2026-10-19; earlier rows are a run-in.

Coverage is the share of real moves that stayed inside the range. Confidence intervals (90%) are clustered by issue hour, because coins move together. PASS when the whole interval lies inside the band.

| Sample | Test | Horizon | Claimed | Forecasts | Issue hours | Coverage | 90% CI | Pass band | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| Primary (on time, from day 0) | R1 | next 1 h | 68% | 59800 | 1186 | 66.4% | 64.2–68.5% | 63–73% | PASS |
| Primary (on time, from day 0) | R2 | next 1 h | 95% | 59800 | 1186 | 94.1% | 92.9–95.2% | 92–98% | PASS |
| Primary (on time, from day 0) | R3 | next 24 h | 68% | 58650 | 1163 | 66.0% | 60.4–71.6% | 63–73% | inconclusive |
| Primary (on time, from day 0) | R4 | next 24 h | 95% | 58650 | 1163 | 92.0% | 88.6–95.4% | 92–98% | inconclusive |
| All rows from day 0, including back-filled | R1 | next 1 h | 68% | 62450 | 1188 | 66.3% | 64.2–68.5% | 63–73% | PASS |
| All rows from day 0, including back-filled | R2 | next 1 h | 95% | 62450 | 1188 | 94.1% | 92.9–95.2% | 92–98% | PASS |
| All rows from day 0, including back-filled | R3 | next 24 h | 68% | 61250 | 1165 | 66.0% | 60.4–71.5% | 63–73% | inconclusive |
| All rows from day 0, including back-filled | R4 | next 24 h | 95% | 61250 | 1165 | 92.0% | 88.6–95.4% | 92–98% | inconclusive |
| Run-in (before day 0) | R1 | next 1 h | 68% | 14250 | 281 | 71.0% | 67.6–74.5% | 63–73% | inconclusive |
| Run-in (before day 0) | R2 | next 1 h | 95% | 14250 | 281 | 95.2% | 93.6–96.8% | 92–98% | PASS |
| Run-in (before day 0) | R3 | next 24 h | 68% | 14250 | 281 | 72.1% | – | 63–73% | too few data yet |
| Run-in (before day 0) | R4 | next 24 h | 95% | 14250 | 281 | 97.3% | – | 92–98% | too few data yet |

Coins furthest from the 68% claim on the 24-hour range (primary sample):

| Coin | Coverage | Forecasts |
|---|---|---|
| BTC | 54% | 1173 |
| TRX | 55% | 1173 |
| BNB | 58% | 1173 |
| ETH | 59% | 1173 |
| SOL | 60% | 1173 |
| FIL | 72% | 1173 |
| OP | 72% | 1173 |
| TIA | 72% | 1173 |
| FET | 73% | 1173 |
| WLD | 73% | 1173 |

Information only, not investment advice.
