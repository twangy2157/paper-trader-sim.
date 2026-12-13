# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-13T03:19:10Z. Bankroll cash (research-selected trades): 311.72122454484645. Open positions: 20. Pools on watchlist: 33.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 30 | 27% | -22.8% | -44 to -1 | -688 |
| momentum, not picked | 5286 | 13% | -61.2% | -63 to -60 | -324096 |
| all momentum | 5316 | 13% | -61.0% | -63 to -59 | -324785 |
| control | 6021 | 7% | -19.3% | -20 to -18 | -116983 |
| dip buy | 61 | 28% | -12.8% | -28 to 3 | -785 |
| proven pools | 186 | 25% | -41.2% | -49 to -34 | -7680 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -61% (5295, 13%) | -19% (6021, 7%) | -13% (61, 28%) | -41% (186, 25%) |
| wide_sl50_tp100 | -61% (5295, 15%) | -20% (6021, 7%) | -11% (61, 33%) | -41% (186, 25%) |
| sl30_tp50 | -64% (5295, 15%) | -19% (6021, 8%) | -16% (61, 36%) | -41% (186, 25%) |
| sl50_tp50 | -63% (5295, 17%) | -20% (6021, 8%) | -15% (61, 41%) | -42% (186, 26%) |
| no_stop_tp100 | -61% (5295, 15%) | -20% (6021, 7%) | -12% (61, 33%) | -41% (186, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 155215. Outcomes:

- missed_window: 97438
- low_liquidity: 28513
- proven_liquidity_gone: 13249
- no_momentum: 6075
- research_failed: 5295
- simulated failed buy: 2088
- proven_low_volume: 1974
- proven_price_collapsed_or_parabolic: 213
- proven: 187
- proven_no_uptrend: 92
- dip: 61
- research_passed: 30

Warning: 1288 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
