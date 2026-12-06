# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-06T01:49:38Z. Bankroll cash (research-selected trades): 380.4760972515195. Open positions: 20. Pools on watchlist: 38.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 28 | 29% | -22.0% | -44 to 2 | -620 |
| momentum, not picked | 4663 | 13% | -62.8% | -64 to -61 | -293324 |
| all momentum | 4691 | 13% | -62.6% | -64 to -61 | -293943 |
| control | 5464 | 6% | -19.5% | -21 to -19 | -106911 |
| dip buy | 53 | 28% | -12.6% | -29 to 4 | -669 |
| proven pools | 160 | 28% | -36.7% | -45 to -29 | -5893 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -63% (4670, 13%) | -19% (5464, 6%) | -13% (53, 28%) | -37% (160, 28%) |
| wide_sl50_tp100 | -62% (4670, 14%) | -20% (5464, 7%) | -13% (53, 32%) | -38% (160, 28%) |
| sl30_tp50 | -65% (4670, 15%) | -20% (5464, 7%) | -14% (53, 38%) | -37% (160, 29%) |
| sl50_tp50 | -65% (4670, 16%) | -20% (5464, 8%) | -15% (53, 42%) | -38% (160, 29%) |
| no_stop_tp100 | -62% (4670, 15%) | -20% (5464, 7%) | -13% (53, 32%) | -38% (160, 28%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 143299. Outcomes:

- missed_window: 91160
- low_liquidity: 25526
- proven_liquidity_gone: 12193
- no_momentum: 5518
- research_failed: 4670
- simulated failed buy: 1895
- proven_low_volume: 1823
- proven_price_collapsed_or_parabolic: 192
- proven: 163
- proven_no_uptrend: 78
- dip: 53
- research_passed: 28

Warning: 1169 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
