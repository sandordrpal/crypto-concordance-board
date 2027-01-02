# Live calibration of the board's typical-move ranges

Updated 2027-01-02 12:03 UTC. Rules and pass bands are fixed in [LIVE_TEST.md](https://github.com/sandordrpal/crypto-concordance-board/blob/main/research/LIVE_TEST.md) (R1-R4). Primary analysis: on-time forecasts from 2026-10-19; earlier rows are a run-in.

Coverage is the share of real moves that stayed inside the range. Confidence intervals (90%) are clustered by issue hour, because coins move together. PASS when the whole interval lies inside the band.

| Sample | Test | Horizon | Claimed | Forecasts | Issue hours | Coverage | 90% CI | Pass band | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| Primary (on time, from day 0) | R1 | next 1 h | 68% | 91200 | 1807 | 68.6% | 67.0–70.3% | 63–73% | PASS |
| Primary (on time, from day 0) | R2 | next 1 h | 95% | 91200 | 1807 | 95.2% | 94.4–96.0% | 92–98% | PASS |
| Primary (on time, from day 0) | R3 | next 24 h | 68% | 90000 | 1784 | 68.8% | 64.7–72.9% | 63–73% | PASS |
| Primary (on time, from day 0) | R4 | next 24 h | 95% | 90000 | 1784 | 94.4% | 92.0–96.7% | 92–98% | PASS |
| All rows from day 0, including back-filled | R1 | next 1 h | 68% | 95300 | 1812 | 68.7% | 67.0–70.3% | 63–73% | PASS |
| All rows from day 0, including back-filled | R2 | next 1 h | 95% | 95300 | 1812 | 95.2% | 94.4–96.0% | 92–98% | PASS |
| All rows from day 0, including back-filled | R3 | next 24 h | 68% | 94050 | 1789 | 68.8% | 64.7–72.9% | 63–73% | PASS |
| All rows from day 0, including back-filled | R4 | next 24 h | 95% | 94050 | 1789 | 94.4% | 92.0–96.7% | 92–98% | PASS |
| Run-in (before day 0) | R1 | next 1 h | 68% | 14250 | 281 | 71.0% | 67.6–74.5% | 63–73% | inconclusive |
| Run-in (before day 0) | R2 | next 1 h | 95% | 14250 | 281 | 95.2% | 93.6–96.8% | 92–98% | PASS |
| Run-in (before day 0) | R3 | next 24 h | 68% | 14250 | 281 | 72.1% | – | 63–73% | too few data yet |
| Run-in (before day 0) | R4 | next 24 h | 95% | 14250 | 281 | 97.3% | – | 92–98% | too few data yet |

Coins furthest from the 68% claim on the 24-hour range (primary sample):

| Coin | Coverage | Forecasts |
|---|---|---|
| BTC | 60% | 1800 |
| BNB | 64% | 1800 |
| ETH | 64% | 1800 |
| ETC | 65% | 1800 |
| ZEC | 65% | 1800 |
| FET | 72% | 1800 |
| INJ | 73% | 1800 |
| FIL | 73% | 1800 |
| TIA | 74% | 1800 |
| QNT | 74% | 1800 |

Information only, not investment advice.
