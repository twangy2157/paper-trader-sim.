# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-23T07:07:13Z. Bankroll cash (research-selected trades): 308.34023255762156. Open positions: 17. Pools on watchlist: 41.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 36 | 28% | -19.1% | -39 to 1 | -692 |
| momentum, not picked | 6319 | 14% | -59.9% | -61 to -58 | -379324 |
| all momentum | 6355 | 14% | -59.7% | -61 to -58 | -380015 |
| control | 7104 | 7% | -18.9% | -20 to -18 | -135138 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 227 | 26% | -40.3% | -47 to -33 | -9163 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6334, 14%) | -19% (7104, 7%) | -14% (67, 25%) | -40% (227, 26%) |
| wide_sl50_tp100 | -60% (6334, 15%) | -19% (7104, 7%) | -12% (67, 30%) | -41% (227, 26%) |
| sl30_tp50 | -63% (6334, 15%) | -19% (7104, 8%) | -17% (67, 33%) | -41% (227, 26%) |
| sl50_tp50 | -62% (6334, 17%) | -19% (7104, 8%) | -16% (67, 37%) | -41% (227, 26%) |
| no_stop_tp100 | -60% (6334, 15%) | -19% (7104, 8%) | -13% (67, 30%) | -41% (227, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 182770. Outcomes:

- missed_window: 113095
- low_liquidity: 34645
- proven_liquidity_gone: 16165
- no_momentum: 7152
- research_failed: 6330
- simulated failed buy: 2450
- proven_low_volume: 2250
- proven_price_collapsed_or_parabolic: 241
- proven: 229
- proven_no_uptrend: 110
- dip: 67
- research_passed: 36

Warning: 1481 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
