# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-18T08:19:56Z. Bankroll cash (research-selected trades): 357.20648743230527. Open positions: 14. Pools on watchlist: 63.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 31 | 29% | -20.6% | -42 to 1 | -643 |
| momentum, not picked | 5715 | 14% | -60.7% | -62 to -59 | -347292 |
| all momentum | 5746 | 14% | -60.5% | -62 to -59 | -347935 |
| control | 6390 | 7% | -19.2% | -20 to -18 | -122989 |
| dip buy | 63 | 27% | -12.6% | -27 to 2 | -799 |
| proven pools | 198 | 24% | -40.9% | -48 to -33 | -8106 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -61% (5725, 14%) | -19% (6390, 7%) | -13% (63, 27%) | -41% (198, 24%) |
| wide_sl50_tp100 | -60% (5725, 15%) | -19% (6390, 7%) | -11% (63, 32%) | -41% (198, 25%) |
| sl30_tp50 | -63% (5725, 15%) | -19% (6390, 8%) | -15% (63, 35%) | -41% (198, 25%) |
| sl50_tp50 | -63% (5725, 17%) | -19% (6390, 8%) | -15% (63, 40%) | -41% (198, 25%) |
| no_stop_tp100 | -60% (5725, 15%) | -20% (6390, 7%) | -12% (63, 32%) | -41% (198, 25%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 165420. Outcomes:

- missed_window: 103615
- low_liquidity: 30576
- proven_liquidity_gone: 14160
- no_momentum: 6440
- research_failed: 5721
- simulated failed buy: 2226
- proven_low_volume: 2073
- proven_price_collapsed_or_parabolic: 221
- proven: 200
- proven_no_uptrend: 94
- dip: 63
- research_passed: 31

Warning: 1359 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
