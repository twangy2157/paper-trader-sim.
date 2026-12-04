# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-04T22:25:08Z. Bankroll cash (research-selected trades): 422.4215512157308. Open positions: 23. Pools on watchlist: 50.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 27 | 30% | -21.2% | -46 to 4 | -578 |
| momentum, not picked | 4504 | 13% | -63.2% | -65 to -61 | -285224 |
| all momentum | 4531 | 13% | -63.0% | -65 to -61 | -285802 |
| control | 5346 | 6% | -19.4% | -20 to -18 | -104154 |
| dip buy | 50 | 28% | -13.7% | -30 to 2 | -686 |
| proven pools | 151 | 30% | -34.2% | -42 to -26 | -5178 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -63% (4510, 13%) | -19% (5346, 6%) | -14% (50, 28%) | -34% (151, 30%) |
| wide_sl50_tp100 | -63% (4510, 14%) | -20% (5346, 7%) | -14% (50, 32%) | -35% (151, 30%) |
| sl30_tp50 | -65% (4510, 15%) | -20% (5346, 7%) | -17% (50, 34%) | -34% (151, 30%) |
| sl50_tp50 | -65% (4510, 16%) | -20% (5346, 8%) | -18% (50, 38%) | -35% (151, 30%) |
| no_stop_tp100 | -63% (4510, 14%) | -20% (5346, 7%) | -13% (50, 32%) | -36% (151, 30%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 140258. Outcomes:

- missed_window: 89481
- low_liquidity: 24851
- proven_liquidity_gone: 11900
- no_momentum: 5399
- research_failed: 4518
- simulated failed buy: 1836
- proven_low_volume: 1780
- proven_price_collapsed_or_parabolic: 188
- proven: 151
- proven_no_uptrend: 77
- dip: 50
- research_passed: 27

Warning: 1139 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
