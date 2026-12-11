# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-11T10:21:51Z. Bankroll cash (research-selected trades): 311.72122454484645. Open positions: 27. Pools on watchlist: 38.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 30 | 27% | -22.8% | -44 to -1 | -688 |
| momentum, not picked | 5124 | 13% | -61.7% | -63 to -60 | -316413 |
| all momentum | 5154 | 13% | -61.4% | -63 to -60 | -317101 |
| control | 5896 | 7% | -19.5% | -20 to -19 | -115300 |
| dip buy | 60 | 27% | -14.5% | -29 to 0 | -873 |
| proven pools | 181 | 25% | -40.1% | -48 to -32 | -7274 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -62% (5133, 13%) | -19% (5896, 7%) | -14% (60, 27%) | -40% (181, 25%) |
| wide_sl50_tp100 | -61% (5133, 15%) | -20% (5896, 7%) | -13% (60, 32%) | -40% (181, 26%) |
| sl30_tp50 | -64% (5133, 15%) | -20% (5896, 8%) | -17% (60, 35%) | -40% (181, 26%) |
| sl50_tp50 | -64% (5133, 17%) | -20% (5896, 8%) | -16% (60, 40%) | -40% (181, 27%) |
| no_stop_tp100 | -61% (5133, 15%) | -20% (5896, 7%) | -14% (60, 32%) | -40% (181, 27%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 152545. Outcomes:

- missed_window: 96227
- low_liquidity: 27717
- proven_liquidity_gone: 12960
- no_momentum: 5947
- research_failed: 5143
- simulated failed buy: 2041
- proven_low_volume: 1938
- proven_price_collapsed_or_parabolic: 210
- proven: 181
- proven_no_uptrend: 90
- dip: 61
- research_passed: 30

Warning: 1262 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
