# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-20T17:15:27Z. Bankroll cash (research-selected trades): 353.50631581004126. Open positions: 21. Pools on watchlist: 56.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 35 | 29% | -18.3% | -38 to 1 | -646 |
| momentum, not picked | 6052 | 14% | -60.2% | -62 to -59 | -365122 |
| all momentum | 6087 | 14% | -60.0% | -61 to -58 | -365768 |
| control | 6789 | 7% | -19.0% | -20 to -18 | -129764 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 213 | 25% | -40.3% | -47 to -33 | -8592 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6066, 14%) | -19% (6789, 7%) | -14% (67, 25%) | -40% (213, 25%) |
| wide_sl50_tp100 | -60% (6066, 15%) | -19% (6789, 7%) | -12% (67, 30%) | -40% (213, 26%) |
| sl30_tp50 | -63% (6066, 16%) | -19% (6789, 8%) | -17% (67, 33%) | -41% (213, 26%) |
| sl50_tp50 | -63% (6066, 17%) | -19% (6789, 8%) | -16% (67, 37%) | -41% (213, 26%) |
| no_stop_tp100 | -60% (6066, 15%) | -19% (6789, 7%) | -13% (67, 30%) | -41% (213, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 174627. Outcomes:

- missed_window: 108661
- low_liquidity: 32606
- proven_liquidity_gone: 15274
- no_momentum: 6843
- research_failed: 6061
- simulated failed buy: 2362
- proven_low_volume: 2170
- proven_price_collapsed_or_parabolic: 232
- proven: 215
- proven_no_uptrend: 101
- dip: 67
- research_passed: 35

Warning: 1426 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
