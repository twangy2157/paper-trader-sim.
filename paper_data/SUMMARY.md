# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-09T05:47:39Z. Bankroll cash (research-selected trades): 311.72122454484645. Open positions: 28. Pools on watchlist: 38.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 30 | 27% | -22.8% | -44 to -1 | -688 |
| momentum, not picked | 4980 | 13% | -62.1% | -64 to -60 | -309510 |
| all momentum | 5010 | 13% | -61.8% | -63 to -60 | -310199 |
| control | 5769 | 7% | -19.4% | -20 to -19 | -112709 |
| dip buy | 55 | 27% | -14.7% | -30 to 2 | -812 |
| proven pools | 171 | 27% | -39.1% | -47 to -31 | -6699 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -62% (4989, 13%) | -19% (5769, 7%) | -15% (55, 27%) | -39% (171, 27%) |
| wide_sl50_tp100 | -62% (4989, 14%) | -20% (5769, 7%) | -15% (55, 31%) | -39% (171, 27%) |
| sl30_tp50 | -64% (4989, 15%) | -20% (5769, 7%) | -16% (55, 36%) | -39% (171, 27%) |
| sl50_tp50 | -64% (4989, 16%) | -20% (5769, 8%) | -18% (55, 40%) | -39% (171, 28%) |
| no_stop_tp100 | -62% (4989, 15%) | -20% (5769, 7%) | -16% (55, 31%) | -40% (171, 27%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 148891. Outcomes:

- missed_window: 94035
- low_liquidity: 26872
- proven_liquidity_gone: 12716
- no_momentum: 5826
- research_failed: 4993
- simulated failed buy: 1996
- proven_low_volume: 1908
- proven_price_collapsed_or_parabolic: 203
- proven: 173
- proven_no_uptrend: 84
- dip: 55
- research_passed: 30

Warning: 1233 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
