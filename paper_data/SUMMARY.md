# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-09T05:58:10Z. Bankroll cash (research-selected trades): 311.72122454484645. Open positions: 24. Pools on watchlist: 30.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 30 | 27% | -22.8% | -44 to -1 | -688 |
| momentum, not picked | 4985 | 13% | -62.0% | -64 to -60 | -309536 |
| all momentum | 5015 | 13% | -61.8% | -63 to -60 | -310224 |
| control | 5771 | 7% | -19.4% | -20 to -18 | -112726 |
| dip buy | 55 | 27% | -14.7% | -30 to 2 | -812 |
| proven pools | 171 | 27% | -39.1% | -47 to -31 | -6699 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -62% (4994, 13%) | -19% (5771, 7%) | -15% (55, 27%) | -39% (171, 27%) |
| wide_sl50_tp100 | -62% (4994, 14%) | -20% (5771, 7%) | -15% (55, 31%) | -39% (171, 27%) |
| sl30_tp50 | -64% (4994, 15%) | -20% (5771, 7%) | -16% (55, 36%) | -39% (171, 27%) |
| sl50_tp50 | -64% (4994, 16%) | -20% (5771, 8%) | -18% (55, 40%) | -39% (171, 28%) |
| no_stop_tp100 | -62% (4994, 15%) | -20% (5771, 7%) | -16% (55, 31%) | -40% (171, 27%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 148922. Outcomes:

- missed_window: 94056
- low_liquidity: 26875
- proven_liquidity_gone: 12718
- no_momentum: 5827
- research_failed: 4993
- simulated failed buy: 1996
- proven_low_volume: 1909
- proven_price_collapsed_or_parabolic: 203
- proven: 175
- proven_no_uptrend: 85
- dip: 55
- research_passed: 30

Warning: 1233 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
