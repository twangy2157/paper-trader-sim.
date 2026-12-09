# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-09T07:42:09Z. Bankroll cash (research-selected trades): 311.72122454484645. Open positions: 31. Pools on watchlist: 29.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 30 | 27% | -22.8% | -44 to -1 | -688 |
| momentum, not picked | 4999 | 13% | -62.0% | -64 to -60 | -310228 |
| all momentum | 5029 | 13% | -61.7% | -63 to -60 | -310917 |
| control | 5790 | 7% | -19.4% | -20 to -19 | -112987 |
| dip buy | 55 | 27% | -14.7% | -30 to 2 | -812 |
| proven pools | 171 | 27% | -39.1% | -47 to -31 | -6699 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -62% (5008, 13%) | -19% (5790, 7%) | -15% (55, 27%) | -39% (171, 27%) |
| wide_sl50_tp100 | -62% (5008, 14%) | -20% (5790, 7%) | -15% (55, 31%) | -39% (171, 27%) |
| sl30_tp50 | -64% (5008, 15%) | -20% (5790, 7%) | -16% (55, 36%) | -39% (171, 27%) |
| sl50_tp50 | -64% (5008, 16%) | -20% (5790, 8%) | -18% (55, 40%) | -39% (171, 28%) |
| no_stop_tp100 | -62% (5008, 15%) | -20% (5790, 7%) | -16% (55, 31%) | -40% (171, 27%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 149240. Outcomes:

- missed_window: 94217
- low_liquidity: 26938
- proven_liquidity_gone: 12757
- no_momentum: 5842
- research_failed: 5017
- simulated failed buy: 2001
- proven_low_volume: 1915
- proven_price_collapsed_or_parabolic: 205
- proven: 176
- proven_no_uptrend: 87
- dip: 55
- research_passed: 30

Warning: 1237 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
