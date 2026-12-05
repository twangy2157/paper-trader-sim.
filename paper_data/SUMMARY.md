# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-05T11:20:11Z. Bankroll cash (research-selected trades): 422.4215512157308. Open positions: 28. Pools on watchlist: 26.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 27 | 30% | -21.2% | -46 to 4 | -578 |
| momentum, not picked | 4590 | 13% | -63.1% | -65 to -61 | -289971 |
| all momentum | 4617 | 13% | -62.8% | -65 to -61 | -290549 |
| control | 5406 | 6% | -19.4% | -20 to -18 | -105143 |
| dip buy | 51 | 27% | -13.9% | -30 to 3 | -712 |
| proven pools | 156 | 29% | -36.3% | -44 to -28 | -5679 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -63% (4596, 13%) | -19% (5406, 6%) | -14% (51, 27%) | -36% (156, 29%) |
| wide_sl50_tp100 | -63% (4596, 14%) | -20% (5406, 7%) | -14% (51, 31%) | -37% (156, 29%) |
| sl30_tp50 | -65% (4596, 15%) | -20% (5406, 7%) | -16% (51, 35%) | -36% (156, 29%) |
| sl50_tp50 | -65% (4596, 16%) | -20% (5406, 8%) | -17% (51, 39%) | -37% (156, 29%) |
| no_stop_tp100 | -63% (4596, 15%) | -20% (5406, 7%) | -13% (51, 31%) | -38% (156, 29%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 141970. Outcomes:

- missed_window: 90458
- low_liquidity: 25222
- proven_liquidity_gone: 12052
- no_momentum: 5457
- research_failed: 4610
- simulated failed buy: 1867
- proven_low_volume: 1801
- proven_price_collapsed_or_parabolic: 190
- proven: 157
- proven_no_uptrend: 78
- dip: 51
- research_passed: 27

Warning: 1153 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
