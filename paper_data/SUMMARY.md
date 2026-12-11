# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-11T13:33:32Z. Bankroll cash (research-selected trades): 311.72122454484645. Open positions: 17. Pools on watchlist: 41.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 30 | 27% | -22.8% | -44 to -1 | -688 |
| momentum, not picked | 5163 | 13% | -61.7% | -63 to -60 | -318777 |
| all momentum | 5193 | 13% | -61.4% | -63 to -60 | -319465 |
| control | 5923 | 7% | -19.4% | -20 to -19 | -115700 |
| dip buy | 61 | 28% | -12.8% | -28 to 3 | -785 |
| proven pools | 181 | 25% | -40.1% | -48 to -32 | -7274 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -62% (5172, 13%) | -19% (5923, 7%) | -13% (61, 28%) | -40% (181, 25%) |
| wide_sl50_tp100 | -61% (5172, 15%) | -20% (5923, 7%) | -11% (61, 33%) | -40% (181, 26%) |
| sl30_tp50 | -64% (5172, 15%) | -20% (5923, 8%) | -16% (61, 36%) | -40% (181, 26%) |
| sl50_tp50 | -64% (5172, 16%) | -20% (5923, 8%) | -15% (61, 41%) | -40% (181, 27%) |
| no_stop_tp100 | -61% (5172, 15%) | -20% (5923, 7%) | -12% (61, 33%) | -40% (181, 27%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 153107. Outcomes:

- missed_window: 96493
- low_liquidity: 27873
- proven_liquidity_gone: 13026
- no_momentum: 5975
- research_failed: 5172
- simulated failed buy: 2049
- proven_low_volume: 1946
- proven_price_collapsed_or_parabolic: 211
- proven: 181
- proven_no_uptrend: 90
- dip: 61
- research_passed: 30

Warning: 1265 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
