# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-04T12:02:57Z. Bankroll cash (research-selected trades): 422.4215512157308. Open positions: 18. Pools on watchlist: 36.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 27 | 30% | -21.2% | -46 to 4 | -578 |
| momentum, not picked | 4481 | 13% | -63.3% | -65 to -62 | -284106 |
| all momentum | 4508 | 13% | -63.1% | -65 to -61 | -284684 |
| control | 5314 | 6% | -19.3% | -20 to -18 | -103231 |
| dip buy | 49 | 29% | -12.5% | -29 to 4 | -616 |
| proven pools | 149 | 30% | -33.3% | -42 to -25 | -4978 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -63% (4487, 13%) | -19% (5314, 6%) | -13% (49, 29%) | -33% (149, 30%) |
| wide_sl50_tp100 | -63% (4487, 14%) | -20% (5314, 7%) | -12% (49, 33%) | -34% (149, 30%) |
| sl30_tp50 | -65% (4487, 15%) | -20% (5314, 7%) | -16% (49, 35%) | -33% (149, 31%) |
| sl50_tp50 | -65% (4487, 16%) | -20% (5314, 8%) | -17% (49, 39%) | -34% (149, 31%) |
| no_stop_tp100 | -63% (4487, 14%) | -20% (5314, 7%) | -11% (49, 33%) | -35% (149, 30%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 139612. Outcomes:

- missed_window: 89131
- low_liquidity: 24679
- proven_liquidity_gone: 11856
- no_momentum: 5366
- research_failed: 4489
- simulated failed buy: 1824
- proven_low_volume: 1775
- proven_price_collapsed_or_parabolic: 188
- proven: 151
- proven_no_uptrend: 77
- dip: 49
- research_passed: 27

Warning: 1132 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
