# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-11T14:45:46Z. Bankroll cash (research-selected trades): 311.72122454484645. Open positions: 22. Pools on watchlist: 52.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 30 | 27% | -22.8% | -44 to -1 | -688 |
| momentum, not picked | 5173 | 13% | -61.6% | -63 to -60 | -319062 |
| all momentum | 5203 | 13% | -61.4% | -63 to -60 | -319750 |
| control | 5931 | 7% | -19.4% | -20 to -19 | -115744 |
| dip buy | 61 | 28% | -12.8% | -28 to 3 | -785 |
| proven pools | 181 | 25% | -40.1% | -48 to -32 | -7274 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -61% (5182, 13%) | -19% (5931, 7%) | -13% (61, 28%) | -40% (181, 25%) |
| wide_sl50_tp100 | -61% (5182, 15%) | -20% (5931, 7%) | -11% (61, 33%) | -40% (181, 26%) |
| sl30_tp50 | -64% (5182, 15%) | -20% (5931, 8%) | -16% (61, 36%) | -40% (181, 26%) |
| sl50_tp50 | -64% (5182, 16%) | -20% (5931, 8%) | -15% (61, 41%) | -40% (181, 27%) |
| no_stop_tp100 | -61% (5182, 15%) | -20% (5931, 7%) | -12% (61, 33%) | -40% (181, 27%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 153364. Outcomes:

- missed_window: 96627
- low_liquidity: 27927
- proven_liquidity_gone: 13067
- no_momentum: 5983
- research_failed: 5185
- simulated failed buy: 2052
- proven_low_volume: 1948
- proven_price_collapsed_or_parabolic: 211
- proven: 183
- proven_no_uptrend: 90
- dip: 61
- research_passed: 30

Warning: 1267 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
