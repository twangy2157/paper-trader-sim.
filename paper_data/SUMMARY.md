# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-13T02:13:39Z. Bankroll cash (research-selected trades): 311.72122454484645. Open positions: 24. Pools on watchlist: 25.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 30 | 27% | -22.8% | -44 to -1 | -688 |
| momentum, not picked | 5275 | 13% | -61.3% | -63 to -60 | -323595 |
| all momentum | 5305 | 13% | -61.0% | -63 to -59 | -324283 |
| control | 6009 | 7% | -19.4% | -20 to -18 | -116922 |
| dip buy | 61 | 28% | -12.8% | -28 to 3 | -785 |
| proven pools | 186 | 25% | -41.2% | -49 to -34 | -7680 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -61% (5284, 13%) | -19% (6009, 7%) | -13% (61, 28%) | -41% (186, 25%) |
| wide_sl50_tp100 | -61% (5284, 15%) | -20% (6009, 7%) | -11% (61, 33%) | -41% (186, 25%) |
| sl30_tp50 | -64% (5284, 15%) | -19% (6009, 8%) | -16% (61, 36%) | -41% (186, 25%) |
| sl50_tp50 | -64% (5284, 17%) | -20% (6009, 8%) | -15% (61, 41%) | -42% (186, 26%) |
| no_stop_tp100 | -61% (5284, 15%) | -20% (6009, 7%) | -12% (61, 33%) | -41% (186, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 155040. Outcomes:

- missed_window: 97367
- low_liquidity: 28468
- proven_liquidity_gone: 13222
- no_momentum: 6065
- research_failed: 5286
- simulated failed buy: 2083
- proven_low_volume: 1968
- proven_price_collapsed_or_parabolic: 212
- proven: 187
- proven_no_uptrend: 91
- dip: 61
- research_passed: 30

Warning: 1285 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
