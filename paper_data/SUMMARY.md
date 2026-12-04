# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-04T09:52:39Z. Bankroll cash (research-selected trades): 422.4215512157308. Open positions: 15. Pools on watchlist: 50.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 27 | 30% | -21.2% | -46 to 4 | -578 |
| momentum, not picked | 4463 | 13% | -63.4% | -65 to -62 | -283326 |
| all momentum | 4490 | 13% | -63.1% | -65 to -61 | -283903 |
| control | 5299 | 6% | -19.3% | -20 to -18 | -102774 |
| dip buy | 49 | 29% | -12.5% | -29 to 4 | -616 |
| proven pools | 149 | 30% | -33.3% | -42 to -25 | -4978 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -63% (4469, 13%) | -19% (5299, 6%) | -13% (49, 29%) | -33% (149, 30%) |
| wide_sl50_tp100 | -63% (4469, 14%) | -20% (5299, 7%) | -12% (49, 33%) | -34% (149, 30%) |
| sl30_tp50 | -65% (4469, 15%) | -19% (5299, 7%) | -16% (49, 35%) | -33% (149, 31%) |
| sl50_tp50 | -65% (4469, 16%) | -20% (5299, 8%) | -17% (49, 39%) | -34% (149, 31%) |
| no_stop_tp100 | -63% (4469, 14%) | -20% (5299, 7%) | -11% (49, 33%) | -35% (149, 30%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 139150. Outcomes:

- missed_window: 88888
- low_liquidity: 24567
- proven_liquidity_gone: 11808
- no_momentum: 5348
- research_failed: 4472
- simulated failed buy: 1816
- proven_low_volume: 1760
- proven_price_collapsed_or_parabolic: 188
- proven: 150
- proven_no_uptrend: 77
- dip: 49
- research_passed: 27

Warning: 1125 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
