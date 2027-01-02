# Live calibration of the board's typical-move ranges

Updated 2027-01-02 11:03 UTC. Rules and pass bands are fixed in [LIVE_TEST.md](https://github.com/sandordrpal/crypto-concordance-board/blob/main/research/LIVE_TEST.md) (R1-R4). Primary analysis: on-time forecasts from 2026-10-19; earlier rows are a run-in.

Coverage is the share of real moves that stayed inside the range. Confidence intervals (90%) are clustered by issue hour, because coins move together. PASS when the whole interval lies inside the band.

| Sample | Test | Horizon | Claimed | Forecasts | Issue hours | Coverage | 90% CI | Pass band | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| Primary (on time, from day 0) | R1 | next 1 h | 68% | 91150 | 1806 | 68.6% | 67.0–70.3% | 63–73% | PASS |
| Primary (on time, from day 0) | R2 | next 1 h | 95% | 91150 | 1806 | 95.2% | 94.4–96.0% | 92–98% | PASS |
| Primary (on time, from day 0) | R3 | next 24 h | 68% | 89950 | 1783 | 68.9% | 64.8–73.0% | 63–73% | PASS |
| Primary (on time, from day 0) | R4 | next 24 h | 95% | 89950 | 1783 | 94.4% | 92.0–96.7% | 92–98% | PASS |
| All rows from day 0, including back-filled | R1 | next 1 h | 68% | 95250 | 1811 | 68.7% | 67.0–70.3% | 63–73% | PASS |
| All rows from day 0, including back-filled | R2 | next 1 h | 95% | 95250 | 1811 | 95.2% | 94.4–96.0% | 92–98% | PASS |
| All rows from day 0, including back-filled | R3 | next 24 h | 68% | 94000 | 1788 | 68.8% | 64.7–72.9% | 63–73% | PASS |
| All rows from day 0, including back-filled | R4 | next 24 h | 95% | 94000 | 1788 | 94.4% | 92.0–96.7% | 92–98% | PASS |
| Run-in (before day 0) | R1 | next 1 h | 68% | 14250 | 281 | 71.0% | 67.6–74.5% | 63–73% | inconclusive |
| Run-in (before day 0) | R2 | next 1 h | 95% | 14250 | 281 | 95.2% | 93.6–96.8% | 92–98% | PASS |
| Run-in (before day 0) | R3 | next 24 h | 68% | 14250 | 281 | 72.1% | – | 63–73% | too few data yet |
| Run-in (before day 0) | R4 | next 24 h | 95% | 14250 | 281 | 97.3% | – | 92–98% | too few data yet |

Coins furthest from the 68% claim on the 24-hour range (primary sample):

| Coin | Coverage | Forecasts |
|---|---|---|
| BTC | 60% | 1799 |
| BNB | 64% | 1799 |
| ETH | 64% | 1799 |
| ETC | 65% | 1799 |
| ALGO | 65% | 1799 |
| FET | 72% | 1799 |
| INJ | 73% | 1799 |
| FIL | 73% | 1799 |
| TIA | 74% | 1799 |
| QNT | 74% | 1799 |

Information only, not investment advice.
