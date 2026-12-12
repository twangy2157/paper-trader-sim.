# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-12T08:21:30Z. Bankroll cash (research-selected trades): 311.72122454484645. Open positions: 7. Pools on watchlist: 45.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 30 | 27% | -22.8% | -44 to -1 | -688 |
| momentum, not picked | 5210 | 13% | -61.4% | -63 to -60 | -320268 |
| all momentum | 5240 | 13% | -61.2% | -63 to -60 | -320956 |
| control | 5960 | 7% | -19.4% | -20 to -19 | -116439 |
| dip buy | 61 | 28% | -12.8% | -28 to 3 | -785 |
| proven pools | 183 | 25% | -40.2% | -48 to -33 | -7379 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -61% (5219, 13%) | -19% (5960, 7%) | -13% (61, 28%) | -40% (183, 25%) |
| wide_sl50_tp100 | -61% (5219, 15%) | -20% (5960, 7%) | -11% (61, 33%) | -40% (183, 26%) |
| sl30_tp50 | -64% (5219, 15%) | -20% (5960, 8%) | -16% (61, 36%) | -40% (183, 26%) |
| sl50_tp50 | -64% (5219, 17%) | -20% (5960, 8%) | -15% (61, 41%) | -41% (183, 26%) |
| no_stop_tp100 | -61% (5219, 15%) | -20% (5960, 7%) | -12% (61, 33%) | -40% (183, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 153797. Outcomes:

- missed_window: 96852
- low_liquidity: 28050
- proven_liquidity_gone: 13087
- no_momentum: 6007
- research_failed: 5214
- simulated failed buy: 2060
- proven_low_volume: 1952
- proven_price_collapsed_or_parabolic: 211
- proven: 183
- proven_no_uptrend: 90
- dip: 61
- research_passed: 30

Warning: 1270 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
