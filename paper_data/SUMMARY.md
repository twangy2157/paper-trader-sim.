# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-12T09:36:40Z. Bankroll cash (research-selected trades): 311.72122454484645. Open positions: 24. Pools on watchlist: 26.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 30 | 27% | -22.8% | -44 to -1 | -688 |
| momentum, not picked | 5217 | 13% | -61.3% | -63 to -60 | -320523 |
| all momentum | 5247 | 13% | -61.1% | -63 to -59 | -321211 |
| control | 5965 | 7% | -19.5% | -20 to -19 | -116599 |
| dip buy | 61 | 28% | -12.8% | -28 to 3 | -785 |
| proven pools | 183 | 25% | -40.2% | -48 to -33 | -7379 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -61% (5226, 13%) | -19% (5965, 7%) | -13% (61, 28%) | -40% (183, 25%) |
| wide_sl50_tp100 | -61% (5226, 15%) | -20% (5965, 7%) | -11% (61, 33%) | -40% (183, 26%) |
| sl30_tp50 | -64% (5226, 15%) | -20% (5965, 8%) | -16% (61, 36%) | -40% (183, 26%) |
| sl50_tp50 | -64% (5226, 17%) | -20% (5965, 8%) | -15% (61, 41%) | -41% (183, 26%) |
| no_stop_tp100 | -61% (5226, 15%) | -20% (5965, 7%) | -12% (61, 33%) | -40% (183, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 154040. Outcomes:

- missed_window: 96959
- low_liquidity: 28119
- proven_liquidity_gone: 13115
- no_momentum: 6021
- research_failed: 5227
- simulated failed buy: 2065
- proven_low_volume: 1957
- proven_price_collapsed_or_parabolic: 211
- proven: 185
- proven_no_uptrend: 90
- dip: 61
- research_passed: 30

Warning: 1273 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
