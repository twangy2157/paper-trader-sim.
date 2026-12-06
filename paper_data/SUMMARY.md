# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-06T10:29:30Z. Bankroll cash (research-selected trades): 380.4760972515195. Open positions: 24. Pools on watchlist: 35.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 28 | 29% | -22.0% | -44 to 2 | -620 |
| momentum, not picked | 4705 | 13% | -62.6% | -64 to -61 | -295089 |
| all momentum | 4733 | 13% | -62.4% | -64 to -61 | -295709 |
| control | 5499 | 6% | -19.5% | -20 to -19 | -107809 |
| dip buy | 53 | 28% | -12.6% | -29 to 4 | -669 |
| proven pools | 163 | 28% | -37.1% | -46 to -29 | -6060 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -62% (4712, 13%) | -20% (5499, 6%) | -13% (53, 28%) | -37% (163, 28%) |
| wide_sl50_tp100 | -62% (4712, 14%) | -20% (5499, 7%) | -13% (53, 32%) | -38% (163, 28%) |
| sl30_tp50 | -65% (4712, 15%) | -20% (5499, 7%) | -14% (53, 38%) | -37% (163, 29%) |
| sl50_tp50 | -65% (4712, 16%) | -20% (5499, 8%) | -15% (53, 42%) | -38% (163, 29%) |
| no_stop_tp100 | -62% (4712, 15%) | -20% (5499, 7%) | -13% (53, 32%) | -39% (163, 28%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 143980. Outcomes:

- missed_window: 91544
- low_liquidity: 25668
- proven_liquidity_gone: 12240
- no_momentum: 5560
- research_failed: 4711
- simulated failed buy: 1903
- proven_low_volume: 1837
- proven_price_collapsed_or_parabolic: 192
- proven: 164
- proven_no_uptrend: 80
- dip: 53
- research_passed: 28

Warning: 1176 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
