# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-10T17:47:09Z. Bankroll cash (research-selected trades): 311.72122454484645. Open positions: 23. Pools on watchlist: 38.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 30 | 27% | -22.8% | -44 to -1 | -688 |
| momentum, not picked | 5095 | 13% | -61.8% | -63 to -60 | -315324 |
| all momentum | 5125 | 13% | -61.6% | -63 to -60 | -316012 |
| control | 5871 | 7% | -19.5% | -20 to -19 | -114853 |
| dip buy | 58 | 28% | -13.4% | -30 to 2 | -780 |
| proven pools | 178 | 26% | -39.1% | -46 to -31 | -6974 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -62% (5104, 13%) | -19% (5871, 7%) | -13% (58, 28%) | -39% (178, 26%) |
| wide_sl50_tp100 | -61% (5104, 14%) | -20% (5871, 7%) | -14% (58, 31%) | -39% (178, 26%) |
| sl30_tp50 | -64% (5104, 15%) | -20% (5871, 8%) | -16% (58, 36%) | -39% (178, 26%) |
| sl50_tp50 | -64% (5104, 16%) | -20% (5871, 8%) | -17% (58, 40%) | -39% (178, 27%) |
| no_stop_tp100 | -61% (5104, 15%) | -20% (5871, 7%) | -14% (58, 31%) | -39% (178, 27%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 151915. Outcomes:

- missed_window: 95866
- low_liquidity: 27572
- proven_liquidity_gone: 12918
- no_momentum: 5928
- research_failed: 5102
- simulated failed buy: 2031
- proven_low_volume: 1931
- proven_price_collapsed_or_parabolic: 209
- proven: 180
- proven_no_uptrend: 89
- dip: 59
- research_passed: 30

Warning: 1257 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
