# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-12T05:50:37Z. Bankroll cash (research-selected trades): 311.72122454484645. Open positions: 16. Pools on watchlist: 22.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 30 | 27% | -22.8% | -44 to -1 | -688 |
| momentum, not picked | 5176 | 13% | -61.6% | -63 to -60 | -319267 |
| all momentum | 5206 | 13% | -61.4% | -63 to -60 | -319955 |
| control | 5934 | 7% | -19.4% | -20 to -18 | -115763 |
| dip buy | 61 | 28% | -12.8% | -28 to 3 | -785 |
| proven pools | 182 | 25% | -40.4% | -48 to -33 | -7375 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -61% (5185, 13%) | -19% (5934, 7%) | -13% (61, 28%) | -40% (182, 25%) |
| wide_sl50_tp100 | -61% (5185, 15%) | -20% (5934, 7%) | -11% (61, 33%) | -41% (182, 26%) |
| sl30_tp50 | -64% (5185, 15%) | -20% (5934, 8%) | -16% (61, 36%) | -40% (182, 26%) |
| sl50_tp50 | -64% (5185, 16%) | -20% (5934, 8%) | -15% (61, 41%) | -41% (182, 26%) |
| no_stop_tp100 | -61% (5185, 15%) | -20% (5934, 7%) | -12% (61, 33%) | -41% (182, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 153419. Outcomes:

- missed_window: 96679
- low_liquidity: 27928
- proven_liquidity_gone: 13067
- no_momentum: 5984
- research_failed: 5185
- simulated failed buy: 2053
- proven_low_volume: 1948
- proven_price_collapsed_or_parabolic: 211
- proven: 183
- proven_no_uptrend: 90
- dip: 61
- research_passed: 30

Warning: 1267 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
