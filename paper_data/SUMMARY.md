# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-06T01:17:09Z. Bankroll cash (research-selected trades): 380.4760972515195. Open positions: 24. Pools on watchlist: 24.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 28 | 29% | -22.0% | -44 to 2 | -620 |
| momentum, not picked | 4655 | 13% | -62.8% | -65 to -61 | -292825 |
| all momentum | 4683 | 13% | -62.6% | -64 to -61 | -293445 |
| control | 5461 | 6% | -19.4% | -20 to -18 | -106673 |
| dip buy | 53 | 28% | -12.6% | -29 to 4 | -669 |
| proven pools | 158 | 28% | -36.5% | -45 to -28 | -5786 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -63% (4662, 13%) | -19% (5461, 6%) | -13% (53, 28%) | -37% (158, 28%) |
| wide_sl50_tp100 | -62% (4662, 14%) | -20% (5461, 7%) | -13% (53, 32%) | -38% (158, 28%) |
| sl30_tp50 | -65% (4662, 15%) | -20% (5461, 7%) | -14% (53, 38%) | -36% (158, 29%) |
| sl50_tp50 | -65% (4662, 16%) | -20% (5461, 8%) | -15% (53, 42%) | -37% (158, 29%) |
| no_stop_tp100 | -62% (4662, 15%) | -20% (5461, 7%) | -13% (53, 32%) | -38% (158, 28%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 143175. Outcomes:

- missed_window: 91083
- low_liquidity: 25508
- proven_liquidity_gone: 12179
- no_momentum: 5512
- research_failed: 4668
- simulated failed buy: 1894
- proven_low_volume: 1819
- proven_price_collapsed_or_parabolic: 191
- proven: 162
- proven_no_uptrend: 78
- dip: 53
- research_passed: 28

Warning: 1168 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
