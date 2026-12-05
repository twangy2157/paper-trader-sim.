# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-05T23:52:39Z. Bankroll cash (research-selected trades): 322.4215512157308. Open positions: 25. Pools on watchlist: 56.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 27 | 30% | -21.2% | -46 to 4 | -578 |
| momentum, not picked | 4646 | 13% | -62.8% | -65 to -61 | -292408 |
| all momentum | 4673 | 13% | -62.6% | -64 to -61 | -292985 |
| control | 5448 | 6% | -19.4% | -20 to -18 | -106244 |
| dip buy | 51 | 27% | -13.9% | -30 to 3 | -713 |
| proven pools | 158 | 28% | -36.5% | -45 to -28 | -5786 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -63% (4652, 13%) | -19% (5448, 6%) | -14% (51, 27%) | -37% (158, 28%) |
| wide_sl50_tp100 | -63% (4652, 14%) | -20% (5448, 7%) | -14% (51, 31%) | -38% (158, 28%) |
| sl30_tp50 | -65% (4652, 15%) | -20% (5448, 7%) | -16% (51, 35%) | -36% (158, 29%) |
| sl50_tp50 | -65% (4652, 16%) | -20% (5448, 8%) | -17% (51, 39%) | -37% (158, 29%) |
| no_stop_tp100 | -62% (4652, 15%) | -20% (5448, 7%) | -13% (51, 31%) | -38% (158, 28%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 142890. Outcomes:

- missed_window: 90928
- low_liquidity: 25447
- proven_liquidity_gone: 12147
- no_momentum: 5502
- research_failed: 4654
- simulated failed buy: 1884
- proven_low_volume: 1817
- proven_price_collapsed_or_parabolic: 190
- proven: 162
- proven_no_uptrend: 78
- dip: 53
- research_passed: 28

Warning: 1164 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
