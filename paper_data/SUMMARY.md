# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-18T07:25:53Z. Bankroll cash (research-selected trades): 357.20648743230527. Open positions: 25. Pools on watchlist: 40.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 31 | 29% | -20.6% | -42 to 1 | -643 |
| momentum, not picked | 5702 | 14% | -60.7% | -62 to -59 | -346892 |
| all momentum | 5733 | 14% | -60.5% | -62 to -59 | -347535 |
| control | 6382 | 7% | -19.2% | -20 to -18 | -122809 |
| dip buy | 63 | 27% | -12.6% | -27 to 2 | -799 |
| proven pools | 198 | 24% | -40.9% | -48 to -33 | -8106 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -61% (5712, 14%) | -19% (6382, 7%) | -13% (63, 27%) | -41% (198, 24%) |
| wide_sl50_tp100 | -60% (5712, 15%) | -19% (6382, 7%) | -11% (63, 32%) | -41% (198, 25%) |
| sl30_tp50 | -63% (5712, 15%) | -19% (6382, 8%) | -15% (63, 35%) | -41% (198, 25%) |
| sl50_tp50 | -63% (5712, 17%) | -19% (6382, 8%) | -15% (63, 40%) | -41% (198, 25%) |
| no_stop_tp100 | -60% (5712, 15%) | -20% (6382, 7%) | -12% (63, 32%) | -41% (198, 25%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 165253. Outcomes:

- missed_window: 103531
- low_liquidity: 30538
- proven_liquidity_gone: 14127
- no_momentum: 6435
- research_failed: 5717
- simulated failed buy: 2225
- proven_low_volume: 2072
- proven_price_collapsed_or_parabolic: 221
- proven: 199
- proven_no_uptrend: 94
- dip: 63
- research_passed: 31

Warning: 1359 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
