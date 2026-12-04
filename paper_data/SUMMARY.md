# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-04T12:44:53Z. Bankroll cash (research-selected trades): 422.4215512157308. Open positions: 14. Pools on watchlist: 40.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 27 | 30% | -21.2% | -46 to 4 | -578 |
| momentum, not picked | 4486 | 13% | -63.2% | -65 to -61 | -284151 |
| all momentum | 4513 | 13% | -63.0% | -65 to -61 | -284728 |
| control | 5322 | 6% | -19.4% | -20 to -18 | -103506 |
| dip buy | 49 | 29% | -12.5% | -29 to 4 | -616 |
| proven pools | 149 | 30% | -33.3% | -42 to -25 | -4978 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -63% (4492, 13%) | -19% (5322, 6%) | -13% (49, 29%) | -33% (149, 30%) |
| wide_sl50_tp100 | -63% (4492, 14%) | -20% (5322, 7%) | -12% (49, 33%) | -34% (149, 30%) |
| sl30_tp50 | -65% (4492, 15%) | -20% (5322, 7%) | -16% (49, 35%) | -33% (149, 31%) |
| sl50_tp50 | -65% (4492, 16%) | -20% (5322, 8%) | -17% (49, 39%) | -34% (149, 31%) |
| no_stop_tp100 | -63% (4492, 14%) | -20% (5322, 7%) | -11% (49, 33%) | -35% (149, 30%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 139789. Outcomes:

- missed_window: 89235
- low_liquidity: 24714
- proven_liquidity_gone: 11879
- no_momentum: 5371
- research_failed: 4493
- simulated failed buy: 1826
- proven_low_volume: 1779
- proven_price_collapsed_or_parabolic: 188
- proven: 151
- proven_no_uptrend: 77
- dip: 49
- research_passed: 27

Warning: 1133 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
