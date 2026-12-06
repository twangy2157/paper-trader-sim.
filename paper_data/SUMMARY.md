# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-06T00:45:40Z. Bankroll cash (research-selected trades): 322.4215512157308. Open positions: 25. Pools on watchlist: 59.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 27 | 30% | -21.2% | -46 to 4 | -578 |
| momentum, not picked | 4652 | 13% | -62.9% | -65 to -61 | -292813 |
| all momentum | 4679 | 13% | -62.6% | -64 to -61 | -293391 |
| control | 5456 | 6% | -19.4% | -20 to -18 | -106454 |
| dip buy | 53 | 28% | -12.6% | -29 to 4 | -669 |
| proven pools | 158 | 28% | -36.5% | -45 to -28 | -5786 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -63% (4658, 13%) | -19% (5456, 6%) | -13% (53, 28%) | -37% (158, 28%) |
| wide_sl50_tp100 | -63% (4658, 14%) | -20% (5456, 7%) | -13% (53, 32%) | -38% (158, 28%) |
| sl30_tp50 | -65% (4658, 15%) | -20% (5456, 7%) | -14% (53, 38%) | -36% (158, 29%) |
| sl50_tp50 | -65% (4658, 16%) | -20% (5456, 8%) | -15% (53, 42%) | -37% (158, 29%) |
| no_stop_tp100 | -62% (4658, 15%) | -20% (5456, 7%) | -13% (53, 32%) | -38% (158, 28%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 143051. Outcomes:

- missed_window: 91010
- low_liquidity: 25486
- proven_liquidity_gone: 12163
- no_momentum: 5509
- research_failed: 4663
- simulated failed buy: 1891
- proven_low_volume: 1817
- proven_price_collapsed_or_parabolic: 191
- proven: 162
- proven_no_uptrend: 78
- dip: 53
- research_passed: 28

Warning: 1168 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
