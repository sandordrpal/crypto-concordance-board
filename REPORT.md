# Live calibration of the board's typical-move ranges

Updated 2026-12-11 09:03 UTC. Rules and pass bands are fixed in [LIVE_TEST.md](https://github.com/sandordrpal/crypto-concordance-board/blob/main/research/LIVE_TEST.md) (R1-R4). Primary analysis: on-time forecasts from 2026-10-19; earlier rows are a run-in.

Coverage is the share of real moves that stayed inside the range. Confidence intervals (90%) are clustered by issue hour, because coins move together. PASS when the whole interval lies inside the band.

| Sample | Test | Horizon | Claimed | Forecasts | Issue hours | Coverage | 90% CI | Pass band | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| Primary (on time, from day 0) | R1 | next 1 h | 68% | 64450 | 1279 | 66.6% | 64.6–68.7% | 63–73% | PASS |
| Primary (on time, from day 0) | R2 | next 1 h | 95% | 64450 | 1279 | 94.3% | 93.3–95.4% | 92–98% | PASS |
| Primary (on time, from day 0) | R3 | next 24 h | 68% | 63300 | 1256 | 67.1% | 61.9–72.4% | 63–73% | inconclusive |
| Primary (on time, from day 0) | R4 | next 24 h | 95% | 63300 | 1256 | 92.5% | 89.3–95.7% | 92–98% | inconclusive |
| All rows from day 0, including back-filled | R1 | next 1 h | 68% | 67300 | 1281 | 66.6% | 64.6–68.6% | 63–73% | PASS |
| All rows from day 0, including back-filled | R2 | next 1 h | 95% | 67300 | 1281 | 94.4% | 93.3–95.4% | 92–98% | PASS |
| All rows from day 0, including back-filled | R3 | next 24 h | 68% | 66100 | 1258 | 67.1% | 61.9–72.4% | 63–73% | inconclusive |
| All rows from day 0, including back-filled | R4 | next 24 h | 95% | 66100 | 1258 | 92.5% | 89.3–95.7% | 92–98% | inconclusive |
| Run-in (before day 0) | R1 | next 1 h | 68% | 14250 | 281 | 71.0% | 67.6–74.5% | 63–73% | inconclusive |
| Run-in (before day 0) | R2 | next 1 h | 95% | 14250 | 281 | 95.2% | 93.6–96.8% | 92–98% | PASS |
| Run-in (before day 0) | R3 | next 24 h | 68% | 14250 | 281 | 72.1% | – | 63–73% | too few data yet |
| Run-in (before day 0) | R4 | next 24 h | 95% | 14250 | 281 | 97.3% | – | 92–98% | too few data yet |

Coins furthest from the 68% claim on the 24-hour range (primary sample):

| Coin | Coverage | Forecasts |
|---|---|---|
| BTC | 55% | 1266 |
| TRX | 58% | 1266 |
| BNB | 59% | 1266 |
| ETH | 60% | 1266 |
| SOL | 61% | 1266 |
| SUI | 71% | 1266 |
| FIL | 73% | 1266 |
| OP | 73% | 1266 |
| TIA | 74% | 1266 |
| WLD | 74% | 1266 |

Information only, not investment advice.
