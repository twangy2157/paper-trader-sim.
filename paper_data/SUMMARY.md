# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-09T06:08:39Z. Bankroll cash (research-selected trades): 311.72122454484645. Open positions: 20. Pools on watchlist: 28.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 30 | 27% | -22.8% | -44 to -1 | -688 |
| momentum, not picked | 4986 | 13% | -62.0% | -64 to -60 | -309636 |
| all momentum | 5016 | 13% | -61.8% | -63 to -60 | -310324 |
| control | 5776 | 7% | -19.5% | -20 to -19 | -112942 |
| dip buy | 55 | 27% | -14.7% | -30 to 2 | -812 |
| proven pools | 171 | 27% | -39.1% | -47 to -31 | -6699 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -62% (4995, 13%) | -19% (5776, 7%) | -15% (55, 27%) | -39% (171, 27%) |
| wide_sl50_tp100 | -62% (4995, 14%) | -20% (5776, 7%) | -15% (55, 31%) | -39% (171, 27%) |
| sl30_tp50 | -64% (4995, 15%) | -20% (5776, 7%) | -16% (55, 36%) | -39% (171, 27%) |
| sl50_tp50 | -64% (4995, 16%) | -20% (5776, 8%) | -18% (55, 40%) | -39% (171, 28%) |
| no_stop_tp100 | -62% (4995, 15%) | -20% (5776, 7%) | -16% (55, 31%) | -40% (171, 27%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 148953. Outcomes:

- missed_window: 94073
- low_liquidity: 26879
- proven_liquidity_gone: 12723
- no_momentum: 5829
- research_failed: 4993
- simulated failed buy: 1997
- proven_low_volume: 1910
- proven_price_collapsed_or_parabolic: 204
- proven: 175
- proven_no_uptrend: 85
- dip: 55
- research_passed: 30

Warning: 1234 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
