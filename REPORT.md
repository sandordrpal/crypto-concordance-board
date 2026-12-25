# Live calibration of the board's typical-move ranges

Updated 2026-12-25 23:03 UTC. Rules and pass bands are fixed in [LIVE_TEST.md](https://github.com/sandordrpal/crypto-concordance-board/blob/main/research/LIVE_TEST.md) (R1-R4). Primary analysis: on-time forecasts from 2026-10-19; earlier rows are a run-in.

Coverage is the share of real moves that stayed inside the range. Confidence intervals (90%) are clustered by issue hour, because coins move together. PASS when the whole interval lies inside the band.

| Sample | Test | Horizon | Claimed | Forecasts | Issue hours | Coverage | 90% CI | Pass band | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| Primary (on time, from day 0) | R1 | next 1 h | 68% | 82100 | 1628 | 67.9% | 66.2–69.6% | 63–73% | PASS |
| Primary (on time, from day 0) | R2 | next 1 h | 95% | 82100 | 1628 | 94.9% | 94.1–95.8% | 92–98% | PASS |
| Primary (on time, from day 0) | R3 | next 24 h | 68% | 80900 | 1605 | 68.3% | 63.8–72.7% | 63–73% | PASS |
| Primary (on time, from day 0) | R4 | next 24 h | 95% | 80900 | 1605 | 93.8% | 91.2–96.4% | 92–98% | inconclusive |
| All rows from day 0, including back-filled | R1 | next 1 h | 68% | 85700 | 1631 | 67.9% | 66.2–69.6% | 63–73% | PASS |
| All rows from day 0, including back-filled | R2 | next 1 h | 95% | 85700 | 1631 | 94.9% | 94.1–95.8% | 92–98% | PASS |
| All rows from day 0, including back-filled | R3 | next 24 h | 68% | 84450 | 1608 | 68.3% | 63.8–72.7% | 63–73% | PASS |
| All rows from day 0, including back-filled | R4 | next 24 h | 95% | 84450 | 1608 | 93.8% | 91.3–96.4% | 92–98% | inconclusive |
| Run-in (before day 0) | R1 | next 1 h | 68% | 14250 | 281 | 71.0% | 67.6–74.5% | 63–73% | inconclusive |
| Run-in (before day 0) | R2 | next 1 h | 95% | 14250 | 281 | 95.2% | 93.6–96.8% | 92–98% | PASS |
| Run-in (before day 0) | R3 | next 24 h | 68% | 14250 | 281 | 72.1% | – | 63–73% | too few data yet |
| Run-in (before day 0) | R4 | next 24 h | 95% | 14250 | 281 | 97.3% | – | 92–98% | too few data yet |

Coins furthest from the 68% claim on the 24-hour range (primary sample):

| Coin | Coverage | Forecasts |
|---|---|---|
| BTC | 57% | 1618 |
| BNB | 62% | 1618 |
| ETH | 63% | 1618 |
| TRX | 63% | 1618 |
| ALGO | 64% | 1618 |
| OP | 72% | 1618 |
| QNT | 73% | 1618 |
| INJ | 73% | 1618 |
| FIL | 73% | 1618 |
| TIA | 73% | 1618 |

Information only, not investment advice.
