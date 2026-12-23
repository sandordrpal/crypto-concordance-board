# Live calibration of the board's typical-move ranges

Updated 2026-12-23 01:03 UTC. Rules and pass bands are fixed in [LIVE_TEST.md](https://github.com/sandordrpal/crypto-concordance-board/blob/main/research/LIVE_TEST.md) (R1-R4). Primary analysis: on-time forecasts from 2026-10-19; earlier rows are a run-in.

Coverage is the share of real moves that stayed inside the range. Confidence intervals (90%) are clustered by issue hour, because coins move together. PASS when the whole interval lies inside the band.

| Sample | Test | Horizon | Claimed | Forecasts | Issue hours | Coverage | 90% CI | Pass band | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| Primary (on time, from day 0) | R1 | next 1 h | 68% | 78500 | 1558 | 67.5% | 65.7–69.3% | 63–73% | PASS |
| Primary (on time, from day 0) | R2 | next 1 h | 95% | 78500 | 1558 | 94.8% | 93.8–95.7% | 92–98% | PASS |
| Primary (on time, from day 0) | R3 | next 24 h | 68% | 77300 | 1535 | 67.7% | 63.1–72.3% | 63–73% | PASS |
| Primary (on time, from day 0) | R4 | next 24 h | 95% | 77300 | 1535 | 93.5% | 90.9–96.2% | 92–98% | inconclusive |
| All rows from day 0, including back-filled | R1 | next 1 h | 68% | 82000 | 1561 | 67.5% | 65.7–69.3% | 63–73% | PASS |
| All rows from day 0, including back-filled | R2 | next 1 h | 95% | 82000 | 1561 | 94.8% | 93.9–95.7% | 92–98% | PASS |
| All rows from day 0, including back-filled | R3 | next 24 h | 68% | 80750 | 1538 | 67.7% | 63.1–72.3% | 63–73% | PASS |
| All rows from day 0, including back-filled | R4 | next 24 h | 95% | 80750 | 1538 | 93.6% | 90.9–96.2% | 92–98% | inconclusive |
| Run-in (before day 0) | R1 | next 1 h | 68% | 14250 | 281 | 71.0% | 67.6–74.5% | 63–73% | inconclusive |
| Run-in (before day 0) | R2 | next 1 h | 95% | 14250 | 281 | 95.2% | 93.6–96.8% | 92–98% | PASS |
| Run-in (before day 0) | R3 | next 24 h | 68% | 14250 | 281 | 72.1% | – | 63–73% | too few data yet |
| Run-in (before day 0) | R4 | next 24 h | 95% | 14250 | 281 | 97.3% | – | 92–98% | too few data yet |

Coins furthest from the 68% claim on the 24-hour range (primary sample):

| Coin | Coverage | Forecasts |
|---|---|---|
| BTC | 58% | 1546 |
| ETH | 62% | 1546 |
| BNB | 62% | 1546 |
| ETC | 62% | 1546 |
| ALGO | 63% | 1546 |
| QNT | 71% | 1546 |
| FIL | 72% | 1546 |
| INJ | 72% | 1546 |
| OP | 73% | 1546 |
| TIA | 73% | 1546 |

Information only, not investment advice.
