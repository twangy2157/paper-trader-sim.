# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-14T10:58:42Z. Bankroll cash (research-selected trades): 357.20648743230527. Open positions: 14. Pools on watchlist: 34.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 31 | 29% | -20.6% | -42 to 1 | -643 |
| momentum, not picked | 5389 | 13% | -61.1% | -63 to -59 | -329633 |
| all momentum | 5420 | 13% | -60.8% | -62 to -59 | -330276 |
| control | 6099 | 7% | -19.4% | -20 to -18 | -118590 |
| dip buy | 61 | 28% | -12.8% | -28 to 3 | -785 |
| proven pools | 190 | 25% | -40.4% | -48 to -33 | -7692 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -61% (5399, 14%) | -19% (6099, 7%) | -13% (61, 28%) | -40% (190, 25%) |
| wide_sl50_tp100 | -61% (5399, 15%) | -20% (6099, 7%) | -11% (61, 33%) | -41% (190, 26%) |
| sl30_tp50 | -64% (5399, 15%) | -19% (6099, 8%) | -16% (61, 36%) | -40% (190, 26%) |
| sl50_tp50 | -63% (5399, 17%) | -20% (6099, 8%) | -15% (61, 41%) | -41% (190, 26%) |
| no_stop_tp100 | -61% (5399, 15%) | -20% (6099, 7%) | -12% (61, 33%) | -41% (190, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 156978. Outcomes:

- missed_window: 98378
- low_liquidity: 28947
- proven_liquidity_gone: 13407
- no_momentum: 6147
- research_failed: 5399
- simulated failed buy: 2118
- proven_low_volume: 1994
- proven_price_collapsed_or_parabolic: 214
- proven: 190
- proven_no_uptrend: 92
- dip: 61
- research_passed: 31

Warning: 1302 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
