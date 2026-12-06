# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-06T11:32:54Z. Bankroll cash (research-selected trades): 380.4760972515195. Open positions: 22. Pools on watchlist: 31.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 28 | 29% | -22.0% | -44 to 2 | -620 |
| momentum, not picked | 4712 | 13% | -62.7% | -64 to -61 | -295698 |
| all momentum | 4740 | 13% | -62.4% | -64 to -61 | -296317 |
| control | 5516 | 6% | -19.5% | -20 to -18 | -107811 |
| dip buy | 53 | 28% | -12.6% | -29 to 4 | -669 |
| proven pools | 163 | 28% | -37.1% | -46 to -29 | -6060 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -63% (4719, 13%) | -19% (5516, 6%) | -13% (53, 28%) | -37% (163, 28%) |
| wide_sl50_tp100 | -62% (4719, 14%) | -20% (5516, 7%) | -13% (53, 32%) | -38% (163, 28%) |
| sl30_tp50 | -65% (4719, 15%) | -20% (5516, 7%) | -14% (53, 38%) | -37% (163, 29%) |
| sl50_tp50 | -65% (4719, 16%) | -20% (5516, 8%) | -15% (53, 42%) | -38% (163, 29%) |
| no_stop_tp100 | -62% (4719, 15%) | -20% (5516, 7%) | -13% (53, 32%) | -39% (163, 28%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 144177. Outcomes:

- missed_window: 91649
- low_liquidity: 25715
- proven_liquidity_gone: 12254
- no_momentum: 5571
- research_failed: 4721
- simulated failed buy: 1906
- proven_low_volume: 1843
- proven_price_collapsed_or_parabolic: 192
- proven: 165
- proven_no_uptrend: 80
- dip: 53
- research_passed: 28

Warning: 1178 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
