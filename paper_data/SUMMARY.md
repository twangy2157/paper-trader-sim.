# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-04T22:14:35Z. Bankroll cash (research-selected trades): 422.4215512157308. Open positions: 27. Pools on watchlist: 69.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 27 | 30% | -21.2% | -46 to 4 | -578 |
| momentum, not picked | 4501 | 13% | -63.2% | -65 to -61 | -284924 |
| all momentum | 4528 | 13% | -63.0% | -65 to -61 | -285502 |
| control | 5343 | 6% | -19.4% | -20 to -18 | -104036 |
| dip buy | 49 | 29% | -12.5% | -29 to 4 | -616 |
| proven pools | 151 | 30% | -34.2% | -42 to -26 | -5178 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -63% (4507, 13%) | -19% (5343, 6%) | -13% (49, 29%) | -34% (151, 30%) |
| wide_sl50_tp100 | -63% (4507, 14%) | -20% (5343, 7%) | -12% (49, 33%) | -35% (151, 30%) |
| sl30_tp50 | -65% (4507, 15%) | -20% (5343, 7%) | -16% (49, 35%) | -34% (151, 30%) |
| sl50_tp50 | -65% (4507, 16%) | -20% (5343, 8%) | -17% (49, 39%) | -35% (151, 30%) |
| no_stop_tp100 | -63% (4507, 14%) | -20% (5343, 7%) | -11% (49, 33%) | -36% (151, 30%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 140213. Outcomes:

- missed_window: 89445
- low_liquidity: 24845
- proven_liquidity_gone: 11900
- no_momentum: 5398
- research_failed: 4516
- simulated failed buy: 1836
- proven_low_volume: 1780
- proven_price_collapsed_or_parabolic: 188
- proven: 151
- proven_no_uptrend: 77
- dip: 50
- research_passed: 27

Warning: 1139 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
