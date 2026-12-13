# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-13T13:07:42Z. Bankroll cash (research-selected trades): 311.72122454484645. Open positions: 15. Pools on watchlist: 40.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 30 | 27% | -22.8% | -44 to -1 | -688 |
| momentum, not picked | 5290 | 13% | -61.2% | -63 to -60 | -324405 |
| all momentum | 5320 | 13% | -61.0% | -63 to -59 | -325093 |
| control | 6027 | 7% | -19.4% | -20 to -18 | -117209 |
| dip buy | 61 | 28% | -12.8% | -28 to 3 | -785 |
| proven pools | 187 | 25% | -41.0% | -49 to -33 | -7684 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -61% (5299, 13%) | -19% (6027, 7%) | -13% (61, 28%) | -41% (187, 25%) |
| wide_sl50_tp100 | -61% (5299, 15%) | -20% (6027, 7%) | -11% (61, 33%) | -41% (187, 25%) |
| sl30_tp50 | -64% (5299, 15%) | -19% (6027, 8%) | -16% (61, 36%) | -41% (187, 25%) |
| sl50_tp50 | -63% (5299, 17%) | -20% (6027, 8%) | -15% (61, 41%) | -41% (187, 26%) |
| no_stop_tp100 | -61% (5299, 15%) | -20% (6027, 7%) | -12% (61, 33%) | -41% (187, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 155298. Outcomes:

- missed_window: 97492
- low_liquidity: 28528
- proven_liquidity_gone: 13254
- no_momentum: 6075
- research_failed: 5299
- simulated failed buy: 2090
- proven_low_volume: 1975
- proven_price_collapsed_or_parabolic: 213
- proven: 189
- proven_no_uptrend: 92
- dip: 61
- research_passed: 30

Warning: 1289 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
