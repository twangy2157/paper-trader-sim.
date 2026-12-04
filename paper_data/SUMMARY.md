# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-04T12:55:34Z. Bankroll cash (research-selected trades): 422.4215512157308. Open positions: 16. Pools on watchlist: 39.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 27 | 30% | -21.2% | -46 to 4 | -578 |
| momentum, not picked | 4487 | 13% | -63.3% | -65 to -61 | -284251 |
| all momentum | 4514 | 13% | -63.0% | -65 to -61 | -284829 |
| control | 5322 | 6% | -19.4% | -20 to -18 | -103506 |
| dip buy | 49 | 29% | -12.5% | -29 to 4 | -616 |
| proven pools | 150 | 30% | -33.8% | -42 to -26 | -5078 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -63% (4493, 13%) | -19% (5322, 6%) | -13% (49, 29%) | -34% (150, 30%) |
| wide_sl50_tp100 | -63% (4493, 14%) | -20% (5322, 7%) | -12% (49, 33%) | -35% (150, 30%) |
| sl30_tp50 | -65% (4493, 15%) | -20% (5322, 7%) | -16% (49, 35%) | -34% (150, 31%) |
| sl50_tp50 | -65% (4493, 16%) | -20% (5322, 8%) | -17% (49, 39%) | -35% (150, 31%) |
| no_stop_tp100 | -63% (4493, 14%) | -20% (5322, 7%) | -11% (49, 33%) | -36% (150, 30%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 139825. Outcomes:

- missed_window: 89250
- low_liquidity: 24723
- proven_liquidity_gone: 11886
- no_momentum: 5374
- research_failed: 4494
- simulated failed buy: 1827
- proven_low_volume: 1779
- proven_price_collapsed_or_parabolic: 188
- proven: 151
- proven_no_uptrend: 77
- dip: 49
- research_passed: 27

Warning: 1133 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
