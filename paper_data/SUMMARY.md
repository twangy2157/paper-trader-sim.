# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-17T22:28:35Z. Bankroll cash (research-selected trades): 357.20648743230527. Open positions: 10. Pools on watchlist: 45.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 31 | 29% | -20.6% | -42 to 1 | -643 |
| momentum, not picked | 5680 | 14% | -60.8% | -62 to -59 | -345699 |
| all momentum | 5711 | 14% | -60.6% | -62 to -59 | -346341 |
| control | 6349 | 7% | -19.2% | -20 to -18 | -122362 |
| dip buy | 63 | 27% | -12.6% | -27 to 2 | -799 |
| proven pools | 198 | 24% | -40.9% | -48 to -33 | -8106 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -61% (5690, 14%) | -19% (6349, 7%) | -13% (63, 27%) | -41% (198, 24%) |
| wide_sl50_tp100 | -60% (5690, 15%) | -19% (6349, 7%) | -11% (63, 32%) | -41% (198, 25%) |
| sl30_tp50 | -63% (5690, 15%) | -19% (6349, 8%) | -15% (63, 35%) | -41% (198, 25%) |
| sl50_tp50 | -63% (5690, 17%) | -19% (6349, 8%) | -15% (63, 40%) | -41% (198, 25%) |
| no_stop_tp100 | -60% (5690, 15%) | -20% (6349, 7%) | -12% (63, 32%) | -41% (198, 25%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 163670. Outcomes:

- missed_window: 102325
- low_liquidity: 30373
- proven_liquidity_gone: 14005
- no_momentum: 6401
- research_failed: 5682
- simulated failed buy: 2210
- proven_low_volume: 2067
- proven_price_collapsed_or_parabolic: 221
- proven: 198
- proven_no_uptrend: 94
- dip: 63
- research_passed: 31

Warning: 1350 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
