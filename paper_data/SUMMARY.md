# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-05T21:19:21Z. Bankroll cash (research-selected trades): 422.4215512157308. Open positions: 26. Pools on watchlist: 44.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 27 | 30% | -21.2% | -46 to 4 | -578 |
| momentum, not picked | 4623 | 13% | -63.0% | -65 to -61 | -291509 |
| all momentum | 4650 | 13% | -62.7% | -64 to -61 | -292087 |
| control | 5426 | 6% | -19.4% | -20 to -18 | -105842 |
| dip buy | 51 | 27% | -13.9% | -30 to 3 | -712 |
| proven pools | 158 | 28% | -36.5% | -45 to -28 | -5786 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -63% (4629, 13%) | -19% (5426, 6%) | -14% (51, 27%) | -37% (158, 28%) |
| wide_sl50_tp100 | -63% (4629, 14%) | -20% (5426, 7%) | -14% (51, 31%) | -38% (158, 28%) |
| sl30_tp50 | -65% (4629, 15%) | -20% (5426, 7%) | -16% (51, 35%) | -36% (158, 29%) |
| sl50_tp50 | -65% (4629, 16%) | -20% (5426, 8%) | -17% (51, 39%) | -37% (158, 29%) |
| no_stop_tp100 | -63% (4629, 15%) | -20% (5426, 7%) | -13% (51, 31%) | -38% (158, 28%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 142419. Outcomes:

- missed_window: 90690
- low_liquidity: 25323
- proven_liquidity_gone: 12100
- no_momentum: 5482
- research_failed: 4637
- simulated failed buy: 1875
- proven_low_volume: 1808
- proven_price_collapsed_or_parabolic: 190
- proven: 158
- proven_no_uptrend: 78
- dip: 51
- research_passed: 27

Warning: 1159 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
