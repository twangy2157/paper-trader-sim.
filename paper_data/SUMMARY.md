# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-09T04:00:10Z. Bankroll cash (research-selected trades): 311.72122454484645. Open positions: 6. Pools on watchlist: 33.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 30 | 27% | -22.8% | -44 to -1 | -688 |
| momentum, not picked | 4965 | 13% | -62.1% | -64 to -60 | -308732 |
| all momentum | 4995 | 13% | -61.9% | -64 to -60 | -309420 |
| control | 5756 | 6% | -19.5% | -20 to -19 | -112498 |
| dip buy | 55 | 27% | -14.7% | -30 to 2 | -812 |
| proven pools | 171 | 27% | -39.1% | -47 to -31 | -6699 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -62% (4974, 13%) | -19% (5756, 6%) | -15% (55, 27%) | -39% (171, 27%) |
| wide_sl50_tp100 | -62% (4974, 14%) | -20% (5756, 7%) | -15% (55, 31%) | -39% (171, 27%) |
| sl30_tp50 | -64% (4974, 15%) | -20% (5756, 7%) | -16% (55, 36%) | -39% (171, 27%) |
| sl50_tp50 | -64% (4974, 16%) | -20% (5756, 8%) | -18% (55, 40%) | -39% (171, 28%) |
| no_stop_tp100 | -62% (4974, 15%) | -20% (5756, 7%) | -16% (55, 31%) | -40% (171, 27%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 148583. Outcomes:

- missed_window: 93890
- low_liquidity: 26790
- proven_liquidity_gone: 12698
- no_momentum: 5804
- research_failed: 4967
- simulated failed buy: 1984
- proven_low_volume: 1907
- proven_price_collapsed_or_parabolic: 203
- proven: 171
- proven_no_uptrend: 84
- dip: 55
- research_passed: 30

Warning: 1222 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
