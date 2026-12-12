# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-12T09:47:31Z. Bankroll cash (research-selected trades): 311.72122454484645. Open positions: 25. Pools on watchlist: 24.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 30 | 27% | -22.8% | -44 to -1 | -688 |
| momentum, not picked | 5220 | 13% | -61.4% | -63 to -60 | -320824 |
| all momentum | 5250 | 13% | -61.1% | -63 to -59 | -321512 |
| control | 5965 | 7% | -19.5% | -20 to -19 | -116599 |
| dip buy | 61 | 28% | -12.8% | -28 to 3 | -785 |
| proven pools | 183 | 25% | -40.2% | -48 to -33 | -7379 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -61% (5229, 13%) | -19% (5965, 7%) | -13% (61, 28%) | -40% (183, 25%) |
| wide_sl50_tp100 | -61% (5229, 15%) | -20% (5965, 7%) | -11% (61, 33%) | -40% (183, 26%) |
| sl30_tp50 | -64% (5229, 15%) | -20% (5965, 8%) | -16% (61, 36%) | -40% (183, 26%) |
| sl50_tp50 | -64% (5229, 17%) | -20% (5965, 8%) | -15% (61, 41%) | -41% (183, 26%) |
| no_stop_tp100 | -61% (5229, 15%) | -20% (5965, 7%) | -12% (61, 33%) | -40% (183, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 154069. Outcomes:

- missed_window: 96972
- low_liquidity: 28128
- proven_liquidity_gone: 13116
- no_momentum: 6021
- research_failed: 5231
- simulated failed buy: 2066
- proven_low_volume: 1958
- proven_price_collapsed_or_parabolic: 211
- proven: 185
- proven_no_uptrend: 90
- dip: 61
- research_passed: 30

Warning: 1274 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
