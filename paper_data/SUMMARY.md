# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-06T01:28:30Z. Bankroll cash (research-selected trades): 380.4760972515195. Open positions: 21. Pools on watchlist: 55.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 28 | 29% | -22.0% | -44 to 2 | -620 |
| momentum, not picked | 4659 | 13% | -62.8% | -65 to -61 | -293018 |
| all momentum | 4687 | 13% | -62.6% | -64 to -61 | -293637 |
| control | 5461 | 6% | -19.4% | -20 to -18 | -106673 |
| dip buy | 53 | 28% | -12.6% | -29 to 4 | -669 |
| proven pools | 159 | 28% | -36.9% | -45 to -29 | -5886 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -63% (4666, 13%) | -19% (5461, 6%) | -13% (53, 28%) | -37% (159, 28%) |
| wide_sl50_tp100 | -62% (4666, 14%) | -20% (5461, 7%) | -13% (53, 32%) | -38% (159, 28%) |
| sl30_tp50 | -65% (4666, 15%) | -20% (5461, 7%) | -14% (53, 38%) | -37% (159, 29%) |
| sl50_tp50 | -65% (4666, 16%) | -20% (5461, 8%) | -15% (53, 42%) | -38% (159, 29%) |
| no_stop_tp100 | -62% (4666, 15%) | -20% (5461, 7%) | -13% (53, 32%) | -39% (159, 28%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 143203. Outcomes:

- missed_window: 91096
- low_liquidity: 25515
- proven_liquidity_gone: 12183
- no_momentum: 5514
- research_failed: 4668
- simulated failed buy: 1894
- proven_low_volume: 1821
- proven_price_collapsed_or_parabolic: 191
- proven: 162
- proven_no_uptrend: 78
- dip: 53
- research_passed: 28

Warning: 1168 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
