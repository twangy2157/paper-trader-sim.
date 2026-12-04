# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-04T23:50:31Z. Bankroll cash (research-selected trades): 422.4215512157308. Open positions: 21. Pools on watchlist: 32.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 27 | 30% | -21.2% | -46 to 4 | -578 |
| momentum, not picked | 4521 | 13% | -63.1% | -65 to -61 | -285907 |
| all momentum | 4548 | 13% | -62.9% | -65 to -61 | -286485 |
| control | 5357 | 6% | -19.4% | -20 to -18 | -104380 |
| dip buy | 50 | 28% | -13.7% | -30 to 2 | -686 |
| proven pools | 151 | 30% | -34.2% | -42 to -26 | -5178 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -63% (4527, 13%) | -19% (5357, 6%) | -14% (50, 28%) | -34% (151, 30%) |
| wide_sl50_tp100 | -63% (4527, 14%) | -20% (5357, 7%) | -14% (50, 32%) | -35% (151, 30%) |
| sl30_tp50 | -65% (4527, 15%) | -20% (5357, 7%) | -17% (50, 34%) | -34% (151, 30%) |
| sl50_tp50 | -65% (4527, 16%) | -20% (5357, 8%) | -18% (50, 38%) | -35% (151, 30%) |
| no_stop_tp100 | -63% (4527, 15%) | -20% (5357, 7%) | -13% (50, 32%) | -36% (151, 30%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 140573. Outcomes:

- missed_window: 89664
- low_liquidity: 24909
- proven_liquidity_gone: 11940
- no_momentum: 5414
- research_failed: 4526
- simulated failed buy: 1840
- proven_low_volume: 1783
- proven_price_collapsed_or_parabolic: 188
- proven: 154
- proven_no_uptrend: 78
- dip: 50
- research_passed: 27

Warning: 1139 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
