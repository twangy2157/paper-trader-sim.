# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-04T10:48:15Z. Bankroll cash (research-selected trades): 422.4215512157308. Open positions: 18. Pools on watchlist: 42.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 27 | 30% | -21.2% | -46 to 4 | -578 |
| momentum, not picked | 4472 | 13% | -63.3% | -65 to -62 | -283555 |
| all momentum | 4499 | 13% | -63.1% | -65 to -61 | -284133 |
| control | 5304 | 6% | -19.3% | -20 to -18 | -102896 |
| dip buy | 49 | 29% | -12.5% | -29 to 4 | -616 |
| proven pools | 149 | 30% | -33.3% | -42 to -25 | -4978 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -63% (4478, 13%) | -19% (5304, 6%) | -13% (49, 29%) | -33% (149, 30%) |
| wide_sl50_tp100 | -63% (4478, 14%) | -20% (5304, 7%) | -12% (49, 33%) | -34% (149, 30%) |
| sl30_tp50 | -65% (4478, 15%) | -19% (5304, 7%) | -16% (49, 35%) | -33% (149, 31%) |
| sl50_tp50 | -65% (4478, 16%) | -20% (5304, 8%) | -17% (49, 39%) | -34% (149, 31%) |
| no_stop_tp100 | -63% (4478, 14%) | -20% (5304, 7%) | -11% (49, 33%) | -35% (149, 30%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 139358. Outcomes:

- missed_window: 89005
- low_liquidity: 24600
- proven_liquidity_gone: 11834
- no_momentum: 5358
- research_failed: 4479
- simulated failed buy: 1821
- proven_low_volume: 1770
- proven_price_collapsed_or_parabolic: 188
- proven: 150
- proven_no_uptrend: 77
- dip: 49
- research_passed: 27

Warning: 1128 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
