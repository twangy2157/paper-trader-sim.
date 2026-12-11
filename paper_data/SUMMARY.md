# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-11T10:10:30Z. Bankroll cash (research-selected trades): 311.72122454484645. Open positions: 29. Pools on watchlist: 25.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 30 | 27% | -22.8% | -44 to -1 | -688 |
| momentum, not picked | 5120 | 13% | -61.6% | -63 to -60 | -316013 |
| all momentum | 5150 | 13% | -61.4% | -63 to -60 | -316701 |
| control | 5895 | 7% | -19.5% | -20 to -19 | -115297 |
| dip buy | 60 | 27% | -14.5% | -29 to 0 | -873 |
| proven pools | 181 | 25% | -40.1% | -48 to -32 | -7274 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -62% (5129, 13%) | -19% (5895, 7%) | -14% (60, 27%) | -40% (181, 25%) |
| wide_sl50_tp100 | -61% (5129, 15%) | -20% (5895, 7%) | -13% (60, 32%) | -40% (181, 26%) |
| sl30_tp50 | -64% (5129, 15%) | -20% (5895, 8%) | -17% (60, 35%) | -40% (181, 26%) |
| sl50_tp50 | -64% (5129, 17%) | -20% (5895, 8%) | -16% (60, 40%) | -40% (181, 27%) |
| no_stop_tp100 | -61% (5129, 15%) | -20% (5895, 7%) | -14% (60, 32%) | -40% (181, 27%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 152522. Outcomes:

- missed_window: 96216
- low_liquidity: 27708
- proven_liquidity_gone: 12960
- no_momentum: 5947
- research_failed: 5140
- simulated failed buy: 2041
- proven_low_volume: 1938
- proven_price_collapsed_or_parabolic: 210
- proven: 181
- proven_no_uptrend: 90
- dip: 61
- research_passed: 30

Warning: 1262 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
