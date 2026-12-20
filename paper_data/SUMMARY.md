# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-20T16:43:29Z. Bankroll cash (research-selected trades): 353.50631581004126. Open positions: 22. Pools on watchlist: 53.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 35 | 29% | -18.3% | -38 to 1 | -646 |
| momentum, not picked | 6048 | 14% | -60.3% | -62 to -59 | -365107 |
| all momentum | 6083 | 14% | -60.0% | -62 to -58 | -365754 |
| control | 6782 | 7% | -19.0% | -20 to -18 | -129533 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 212 | 25% | -40.0% | -47 to -33 | -8492 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6062, 14%) | -19% (6782, 7%) | -14% (67, 25%) | -40% (212, 25%) |
| wide_sl50_tp100 | -60% (6062, 15%) | -19% (6782, 7%) | -12% (67, 30%) | -40% (212, 26%) |
| sl30_tp50 | -63% (6062, 15%) | -19% (6782, 8%) | -17% (67, 33%) | -40% (212, 26%) |
| sl50_tp50 | -63% (6062, 17%) | -19% (6782, 8%) | -16% (67, 37%) | -41% (212, 26%) |
| no_stop_tp100 | -60% (6062, 15%) | -19% (6782, 7%) | -13% (67, 30%) | -40% (212, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 174503. Outcomes:

- missed_window: 108590
- low_liquidity: 32583
- proven_liquidity_gone: 15259
- no_momentum: 6834
- research_failed: 6059
- simulated failed buy: 2360
- proven_low_volume: 2168
- proven_price_collapsed_or_parabolic: 232
- proven: 215
- proven_no_uptrend: 101
- dip: 67
- research_passed: 35

Warning: 1424 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
