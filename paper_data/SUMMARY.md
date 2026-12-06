# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-06T01:06:34Z. Bankroll cash (research-selected trades): 380.4760972515195. Open positions: 23. Pools on watchlist: 28.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 28 | 29% | -22.0% | -44 to 2 | -620 |
| momentum, not picked | 4655 | 13% | -62.8% | -65 to -61 | -292824 |
| all momentum | 4683 | 13% | -62.6% | -64 to -61 | -293444 |
| control | 5458 | 6% | -19.4% | -20 to -18 | -106559 |
| dip buy | 53 | 28% | -12.6% | -29 to 4 | -669 |
| proven pools | 158 | 28% | -36.5% | -45 to -28 | -5786 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -63% (4662, 13%) | -19% (5458, 6%) | -13% (53, 28%) | -37% (158, 28%) |
| wide_sl50_tp100 | -62% (4662, 14%) | -20% (5458, 7%) | -13% (53, 32%) | -38% (158, 28%) |
| sl30_tp50 | -65% (4662, 15%) | -20% (5458, 7%) | -14% (53, 38%) | -36% (158, 29%) |
| sl50_tp50 | -65% (4662, 16%) | -20% (5458, 8%) | -15% (53, 42%) | -37% (158, 29%) |
| no_stop_tp100 | -62% (4662, 15%) | -20% (5458, 7%) | -13% (53, 32%) | -38% (158, 28%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 143142. Outcomes:

- missed_window: 91067
- low_liquidity: 25502
- proven_liquidity_gone: 12175
- no_momentum: 5510
- research_failed: 4666
- simulated failed buy: 1892
- proven_low_volume: 1818
- proven_price_collapsed_or_parabolic: 191
- proven: 162
- proven_no_uptrend: 78
- dip: 53
- research_passed: 28

Warning: 1168 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
