# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-06T00:35:20Z. Bankroll cash (research-selected trades): 322.4215512157308. Open positions: 23. Pools on watchlist: 11.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 27 | 30% | -21.2% | -46 to 4 | -578 |
| momentum, not picked | 4651 | 13% | -62.9% | -65 to -61 | -292908 |
| all momentum | 4678 | 13% | -62.6% | -64 to -61 | -293486 |
| control | 5455 | 6% | -19.4% | -20 to -18 | -106426 |
| dip buy | 53 | 28% | -12.6% | -29 to 4 | -669 |
| proven pools | 158 | 28% | -36.5% | -45 to -28 | -5786 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -63% (4657, 13%) | -19% (5455, 6%) | -13% (53, 28%) | -37% (158, 28%) |
| wide_sl50_tp100 | -63% (4657, 14%) | -20% (5455, 7%) | -13% (53, 32%) | -38% (158, 28%) |
| sl30_tp50 | -65% (4657, 15%) | -20% (5455, 7%) | -14% (53, 38%) | -36% (158, 29%) |
| sl50_tp50 | -65% (4657, 16%) | -20% (5455, 8%) | -15% (53, 42%) | -37% (158, 29%) |
| no_stop_tp100 | -62% (4657, 15%) | -20% (5455, 7%) | -13% (53, 32%) | -38% (158, 28%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 143034. Outcomes:

- missed_window: 91010
- low_liquidity: 25481
- proven_liquidity_gone: 12157
- no_momentum: 5507
- research_failed: 4661
- simulated failed buy: 1889
- proven_low_volume: 1817
- proven_price_collapsed_or_parabolic: 191
- proven: 162
- proven_no_uptrend: 78
- dip: 53
- research_passed: 28

Warning: 1166 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
