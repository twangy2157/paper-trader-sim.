# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-08T21:43:24Z. Bankroll cash (research-selected trades): 311.72122454484645. Open positions: 28. Pools on watchlist: 46.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 30 | 27% | -22.8% | -44 to -1 | -688 |
| momentum, not picked | 4941 | 13% | -62.2% | -64 to -60 | -307726 |
| all momentum | 4971 | 13% | -62.0% | -64 to -60 | -308415 |
| control | 5730 | 7% | -19.4% | -20 to -18 | -111909 |
| dip buy | 55 | 27% | -14.7% | -30 to 2 | -812 |
| proven pools | 170 | 27% | -39.1% | -46 to -31 | -6663 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -62% (4950, 13%) | -19% (5730, 7%) | -15% (55, 27%) | -39% (170, 27%) |
| wide_sl50_tp100 | -62% (4950, 14%) | -20% (5730, 7%) | -15% (55, 31%) | -40% (170, 27%) |
| sl30_tp50 | -65% (4950, 15%) | -20% (5730, 7%) | -16% (55, 36%) | -39% (170, 28%) |
| sl50_tp50 | -64% (4950, 16%) | -20% (5730, 8%) | -18% (55, 40%) | -40% (170, 28%) |
| no_stop_tp100 | -62% (4950, 15%) | -20% (5730, 7%) | -16% (55, 31%) | -41% (170, 27%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 148091. Outcomes:

- missed_window: 93610
- low_liquidity: 26683
- proven_liquidity_gone: 12636
- no_momentum: 5788
- research_failed: 4954
- simulated failed buy: 1980
- proven_low_volume: 1899
- proven_price_collapsed_or_parabolic: 202
- proven: 171
- proven_no_uptrend: 83
- dip: 55
- research_passed: 30

Warning: 1219 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
