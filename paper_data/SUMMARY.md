# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-12T06:12:12Z. Bankroll cash (research-selected trades): 311.72122454484645. Open positions: 8. Pools on watchlist: 24.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 30 | 27% | -22.8% | -44 to -1 | -688 |
| momentum, not picked | 5184 | 13% | -61.6% | -63 to -60 | -319678 |
| all momentum | 5214 | 13% | -61.4% | -63 to -60 | -320366 |
| control | 5939 | 7% | -19.4% | -20 to -18 | -115945 |
| dip buy | 61 | 28% | -12.8% | -28 to 3 | -785 |
| proven pools | 183 | 25% | -40.2% | -48 to -33 | -7378 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -61% (5193, 13%) | -19% (5939, 7%) | -13% (61, 28%) | -40% (183, 25%) |
| wide_sl50_tp100 | -61% (5193, 15%) | -20% (5939, 7%) | -11% (61, 33%) | -40% (183, 26%) |
| sl30_tp50 | -64% (5193, 15%) | -20% (5939, 8%) | -16% (61, 36%) | -40% (183, 26%) |
| sl50_tp50 | -64% (5193, 16%) | -20% (5939, 8%) | -15% (61, 41%) | -41% (183, 26%) |
| no_stop_tp100 | -61% (5193, 15%) | -20% (5939, 7%) | -12% (61, 33%) | -40% (183, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 153461. Outcomes:

- missed_window: 96701
- low_liquidity: 27941
- proven_liquidity_gone: 13067
- no_momentum: 5987
- research_failed: 5188
- simulated failed buy: 2054
- proven_low_volume: 1948
- proven_price_collapsed_or_parabolic: 211
- proven: 183
- proven_no_uptrend: 90
- dip: 61
- research_passed: 30

Warning: 1267 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
