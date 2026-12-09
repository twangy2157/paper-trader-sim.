# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-09T20:39:00Z. Bankroll cash (research-selected trades): 311.72122454484645. Open positions: 9. Pools on watchlist: 0.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 30 | 27% | -22.8% | -44 to -1 | -688 |
| momentum, not picked | 5023 | 13% | -62.0% | -64 to -60 | -311813 |
| all momentum | 5053 | 13% | -61.8% | -63 to -60 | -312502 |
| control | 5807 | 7% | -19.4% | -20 to -18 | -113289 |
| dip buy | 55 | 27% | -14.7% | -30 to 2 | -812 |
| proven pools | 177 | 26% | -39.0% | -47 to -31 | -6921 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -62% (5032, 13%) | -19% (5807, 7%) | -15% (55, 27%) | -39% (177, 26%) |
| wide_sl50_tp100 | -62% (5032, 14%) | -20% (5807, 7%) | -15% (55, 31%) | -39% (177, 27%) |
| sl30_tp50 | -64% (5032, 15%) | -20% (5807, 7%) | -16% (55, 36%) | -39% (177, 27%) |
| sl50_tp50 | -64% (5032, 16%) | -20% (5807, 8%) | -18% (55, 40%) | -39% (177, 27%) |
| no_stop_tp100 | -62% (5032, 15%) | -20% (5807, 7%) | -16% (55, 31%) | -40% (177, 27%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 149576. Outcomes:

- missed_window: 94415
- low_liquidity: 26992
- proven_liquidity_gone: 12808
- no_momentum: 5853
- research_failed: 5029
- simulated failed buy: 2002
- proven_low_volume: 1920
- proven_price_collapsed_or_parabolic: 206
- proven: 177
- proven_no_uptrend: 88
- dip: 56
- research_passed: 30

Warning: 1238 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
