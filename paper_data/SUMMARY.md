# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-09T09:16:11Z. Bankroll cash (research-selected trades): 311.72122454484645. Open positions: 14. Pools on watchlist: 37.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 30 | 27% | -22.8% | -44 to -1 | -688 |
| momentum, not picked | 5020 | 13% | -62.0% | -64 to -60 | -311756 |
| all momentum | 5050 | 13% | -61.8% | -64 to -60 | -312444 |
| control | 5805 | 7% | -19.4% | -20 to -18 | -113180 |
| dip buy | 55 | 27% | -14.7% | -30 to 2 | -812 |
| proven pools | 175 | 26% | -38.9% | -47 to -31 | -6818 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -62% (5029, 13%) | -19% (5805, 7%) | -15% (55, 27%) | -39% (175, 26%) |
| wide_sl50_tp100 | -62% (5029, 14%) | -20% (5805, 7%) | -15% (55, 31%) | -39% (175, 27%) |
| sl30_tp50 | -64% (5029, 15%) | -20% (5805, 7%) | -16% (55, 36%) | -39% (175, 27%) |
| sl50_tp50 | -64% (5029, 16%) | -20% (5805, 8%) | -18% (55, 40%) | -39% (175, 27%) |
| no_stop_tp100 | -62% (5029, 15%) | -20% (5805, 7%) | -16% (55, 31%) | -40% (175, 27%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 149529. Outcomes:

- missed_window: 94374
- low_liquidity: 26988
- proven_liquidity_gone: 12808
- no_momentum: 5852
- research_failed: 5028
- simulated failed buy: 2002
- proven_low_volume: 1920
- proven_price_collapsed_or_parabolic: 206
- proven: 177
- proven_no_uptrend: 88
- dip: 56
- research_passed: 30

Warning: 1238 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
