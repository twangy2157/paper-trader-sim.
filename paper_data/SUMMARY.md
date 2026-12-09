# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-09T05:15:09Z. Bankroll cash (research-selected trades): 311.72122454484645. Open positions: 41. Pools on watchlist: 26.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 30 | 27% | -22.8% | -44 to -1 | -688 |
| momentum, not picked | 4968 | 13% | -62.1% | -64 to -60 | -309033 |
| all momentum | 4998 | 13% | -61.9% | -64 to -60 | -309721 |
| control | 5761 | 6% | -19.5% | -20 to -18 | -112571 |
| dip buy | 55 | 27% | -14.7% | -30 to 2 | -812 |
| proven pools | 171 | 27% | -39.1% | -47 to -31 | -6699 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -62% (4977, 13%) | -19% (5761, 6%) | -15% (55, 27%) | -39% (171, 27%) |
| wide_sl50_tp100 | -62% (4977, 14%) | -20% (5761, 7%) | -15% (55, 31%) | -39% (171, 27%) |
| sl30_tp50 | -65% (4977, 15%) | -20% (5761, 7%) | -16% (55, 36%) | -39% (171, 27%) |
| sl50_tp50 | -64% (4977, 16%) | -20% (5761, 8%) | -18% (55, 40%) | -39% (171, 28%) |
| no_stop_tp100 | -62% (4977, 15%) | -20% (5761, 7%) | -16% (55, 31%) | -40% (171, 27%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 148794. Outcomes:

- missed_window: 93967
- low_liquidity: 26856
- proven_liquidity_gone: 12714
- no_momentum: 5823
- research_failed: 4991
- simulated failed buy: 1992
- proven_low_volume: 1908
- proven_price_collapsed_or_parabolic: 203
- proven: 171
- proven_no_uptrend: 84
- dip: 55
- research_passed: 30

Warning: 1230 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
