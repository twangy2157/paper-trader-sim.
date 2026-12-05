# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-05T09:22:39Z. Bankroll cash (research-selected trades): 422.4215512157308. Open positions: 25. Pools on watchlist: 30.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 27 | 30% | -21.2% | -46 to 4 | -578 |
| momentum, not picked | 4565 | 13% | -63.1% | -65 to -61 | -288539 |
| all momentum | 4592 | 13% | -62.9% | -65 to -61 | -289117 |
| control | 5396 | 6% | -19.4% | -20 to -18 | -105122 |
| dip buy | 51 | 27% | -13.9% | -30 to 3 | -712 |
| proven pools | 156 | 29% | -36.3% | -44 to -28 | -5679 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -63% (4571, 13%) | -19% (5396, 6%) | -14% (51, 27%) | -36% (156, 29%) |
| wide_sl50_tp100 | -63% (4571, 14%) | -20% (5396, 7%) | -14% (51, 31%) | -37% (156, 29%) |
| sl30_tp50 | -65% (4571, 15%) | -20% (5396, 7%) | -16% (51, 35%) | -36% (156, 29%) |
| sl50_tp50 | -65% (4571, 16%) | -20% (5396, 8%) | -17% (51, 39%) | -37% (156, 29%) |
| no_stop_tp100 | -63% (4571, 15%) | -20% (5396, 7%) | -13% (51, 31%) | -38% (156, 29%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 141591. Outcomes:

- missed_window: 90260
- low_liquidity: 25147
- proven_liquidity_gone: 12006
- no_momentum: 5445
- research_failed: 4584
- simulated failed buy: 1856
- proven_low_volume: 1790
- proven_price_collapsed_or_parabolic: 190
- proven: 157
- proven_no_uptrend: 78
- dip: 51
- research_passed: 27

Warning: 1147 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
