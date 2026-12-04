# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-04T12:34:25Z. Bankroll cash (research-selected trades): 422.4215512157308. Open positions: 17. Pools on watchlist: 34.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 27 | 30% | -21.2% | -46 to 4 | -578 |
| momentum, not picked | 4485 | 13% | -63.3% | -65 to -61 | -284147 |
| all momentum | 4512 | 13% | -63.0% | -65 to -61 | -284724 |
| control | 5318 | 6% | -19.3% | -20 to -18 | -103357 |
| dip buy | 49 | 29% | -12.5% | -29 to 4 | -616 |
| proven pools | 149 | 30% | -33.3% | -42 to -25 | -4978 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -63% (4491, 13%) | -19% (5318, 6%) | -13% (49, 29%) | -33% (149, 30%) |
| wide_sl50_tp100 | -63% (4491, 14%) | -20% (5318, 7%) | -12% (49, 33%) | -34% (149, 30%) |
| sl30_tp50 | -65% (4491, 15%) | -20% (5318, 7%) | -16% (49, 35%) | -33% (149, 31%) |
| sl50_tp50 | -65% (4491, 16%) | -20% (5318, 8%) | -17% (49, 39%) | -34% (149, 31%) |
| no_stop_tp100 | -63% (4491, 14%) | -20% (5318, 7%) | -11% (49, 33%) | -35% (149, 30%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 139754. Outcomes:

- missed_window: 89214
- low_liquidity: 24709
- proven_liquidity_gone: 11872
- no_momentum: 5370
- research_failed: 4492
- simulated failed buy: 1826
- proven_low_volume: 1779
- proven_price_collapsed_or_parabolic: 188
- proven: 151
- proven_no_uptrend: 77
- dip: 49
- research_passed: 27

Warning: 1133 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
