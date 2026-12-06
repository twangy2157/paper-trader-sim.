# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-06T09:04:39Z. Bankroll cash (research-selected trades): 380.4760972515195. Open positions: 28. Pools on watchlist: 42.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 28 | 29% | -22.0% | -44 to 2 | -620 |
| momentum, not picked | 4685 | 13% | -62.8% | -65 to -61 | -294651 |
| all momentum | 4713 | 13% | -62.6% | -64 to -61 | -295271 |
| control | 5488 | 6% | -19.5% | -21 to -18 | -107384 |
| dip buy | 53 | 28% | -12.6% | -29 to 4 | -669 |
| proven pools | 163 | 28% | -37.1% | -46 to -29 | -6060 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -63% (4692, 13%) | -19% (5488, 6%) | -13% (53, 28%) | -37% (163, 28%) |
| wide_sl50_tp100 | -62% (4692, 14%) | -20% (5488, 7%) | -13% (53, 32%) | -38% (163, 28%) |
| sl30_tp50 | -65% (4692, 15%) | -20% (5488, 7%) | -14% (53, 38%) | -37% (163, 29%) |
| sl50_tp50 | -65% (4692, 16%) | -20% (5488, 8%) | -15% (53, 42%) | -38% (163, 29%) |
| no_stop_tp100 | -62% (4692, 15%) | -20% (5488, 7%) | -13% (53, 32%) | -39% (163, 28%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 143657. Outcomes:

- missed_window: 91357
- low_liquidity: 25618
- proven_liquidity_gone: 12200
- no_momentum: 5539
- research_failed: 4705
- simulated failed buy: 1899
- proven_low_volume: 1824
- proven_price_collapsed_or_parabolic: 192
- proven: 164
- proven_no_uptrend: 78
- dip: 53
- research_passed: 28

Warning: 1173 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
