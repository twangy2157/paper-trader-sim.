# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-05T23:42:13Z. Bankroll cash (research-selected trades): 422.4215512157308. Open positions: 22. Pools on watchlist: 35.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 27 | 30% | -21.2% | -46 to 4 | -578 |
| momentum, not picked | 4645 | 13% | -62.9% | -65 to -61 | -292373 |
| all momentum | 4672 | 13% | -62.6% | -64 to -61 | -292950 |
| control | 5447 | 6% | -19.4% | -20 to -18 | -106235 |
| dip buy | 51 | 27% | -13.9% | -30 to 3 | -713 |
| proven pools | 158 | 28% | -36.5% | -45 to -28 | -5786 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -63% (4651, 13%) | -19% (5447, 6%) | -14% (51, 27%) | -37% (158, 28%) |
| wide_sl50_tp100 | -63% (4651, 14%) | -20% (5447, 7%) | -14% (51, 31%) | -38% (158, 28%) |
| sl30_tp50 | -65% (4651, 15%) | -20% (5447, 7%) | -16% (51, 35%) | -36% (158, 29%) |
| sl50_tp50 | -65% (4651, 16%) | -20% (5447, 8%) | -17% (51, 39%) | -37% (158, 29%) |
| no_stop_tp100 | -62% (4651, 15%) | -20% (5447, 7%) | -13% (51, 31%) | -38% (158, 28%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 142864. Outcomes:

- missed_window: 90919
- low_liquidity: 25442
- proven_liquidity_gone: 12143
- no_momentum: 5500
- research_failed: 4652
- simulated failed buy: 1884
- proven_low_volume: 1814
- proven_price_collapsed_or_parabolic: 190
- proven: 162
- proven_no_uptrend: 78
- dip: 53
- research_passed: 27

Warning: 1164 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
