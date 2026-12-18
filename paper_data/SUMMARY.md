# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-18T06:53:24Z. Bankroll cash (research-selected trades): 357.20648743230527. Open positions: 17. Pools on watchlist: 38.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 31 | 29% | -20.6% | -42 to 1 | -643 |
| momentum, not picked | 5696 | 14% | -60.8% | -62 to -59 | -346722 |
| all momentum | 5727 | 14% | -60.6% | -62 to -59 | -347365 |
| control | 6381 | 7% | -19.2% | -20 to -18 | -122805 |
| dip buy | 63 | 27% | -12.6% | -27 to 2 | -799 |
| proven pools | 198 | 24% | -40.9% | -48 to -33 | -8106 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -61% (5706, 14%) | -19% (6381, 7%) | -13% (63, 27%) | -41% (198, 24%) |
| wide_sl50_tp100 | -60% (5706, 15%) | -19% (6381, 7%) | -11% (63, 32%) | -41% (198, 25%) |
| sl30_tp50 | -63% (5706, 15%) | -19% (6381, 8%) | -15% (63, 35%) | -41% (198, 25%) |
| sl50_tp50 | -63% (5706, 17%) | -19% (6381, 8%) | -15% (63, 40%) | -41% (198, 25%) |
| no_stop_tp100 | -60% (5706, 15%) | -20% (6381, 7%) | -12% (63, 32%) | -41% (198, 25%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 165136. Outcomes:

- missed_window: 103471
- low_liquidity: 30517
- proven_liquidity_gone: 14108
- no_momentum: 6429
- research_failed: 5708
- simulated failed buy: 2224
- proven_low_volume: 2071
- proven_price_collapsed_or_parabolic: 221
- proven: 199
- proven_no_uptrend: 94
- dip: 63
- research_passed: 31

Warning: 1359 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
