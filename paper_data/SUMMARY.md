# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-23T11:17:36Z. Bankroll cash (research-selected trades): 308.34023255762156. Open positions: 18. Pools on watchlist: 56.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 36 | 28% | -19.1% | -39 to 1 | -692 |
| momentum, not picked | 6352 | 14% | -59.8% | -61 to -58 | -380463 |
| all momentum | 6388 | 14% | -59.6% | -61 to -58 | -381155 |
| control | 7134 | 7% | -18.9% | -20 to -18 | -135424 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 229 | 25% | -40.1% | -47 to -33 | -9210 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6367, 14%) | -19% (7134, 7%) | -14% (67, 25%) | -40% (229, 25%) |
| wide_sl50_tp100 | -59% (6367, 15%) | -19% (7134, 7%) | -12% (67, 30%) | -41% (229, 26%) |
| sl30_tp50 | -62% (6367, 16%) | -19% (7134, 8%) | -17% (67, 33%) | -40% (229, 26%) |
| sl50_tp50 | -62% (6367, 17%) | -19% (7134, 8%) | -16% (67, 37%) | -41% (229, 27%) |
| no_stop_tp100 | -60% (6367, 15%) | -19% (7134, 8%) | -13% (67, 30%) | -41% (229, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 183617. Outcomes:

- missed_window: 113529
- low_liquidity: 34853
- proven_liquidity_gone: 16274
- no_momentum: 7183
- research_failed: 6364
- simulated failed buy: 2472
- proven_low_volume: 2257
- proven_price_collapsed_or_parabolic: 242
- proven: 230
- proven_no_uptrend: 110
- dip: 67
- research_passed: 36

Warning: 1495 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
