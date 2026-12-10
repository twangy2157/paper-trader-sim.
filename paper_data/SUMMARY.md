# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-10T14:26:42Z. Bankroll cash (research-selected trades): 311.72122454484645. Open positions: 9. Pools on watchlist: 46.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 30 | 27% | -22.8% | -44 to -1 | -688 |
| momentum, not picked | 5068 | 13% | -61.9% | -64 to -60 | -314385 |
| all momentum | 5098 | 13% | -61.7% | -63 to -60 | -315073 |
| control | 5840 | 7% | -19.4% | -20 to -18 | -113978 |
| dip buy | 56 | 27% | -15.3% | -31 to 1 | -859 |
| proven pools | 178 | 26% | -39.1% | -46 to -31 | -6974 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -62% (5077, 13%) | -19% (5840, 7%) | -15% (56, 27%) | -39% (178, 26%) |
| wide_sl50_tp100 | -62% (5077, 14%) | -20% (5840, 7%) | -15% (56, 30%) | -39% (178, 26%) |
| sl30_tp50 | -64% (5077, 15%) | -20% (5840, 8%) | -17% (56, 36%) | -39% (178, 26%) |
| sl50_tp50 | -64% (5077, 16%) | -20% (5840, 8%) | -18% (56, 39%) | -39% (178, 27%) |
| no_stop_tp100 | -62% (5077, 15%) | -20% (5840, 7%) | -16% (56, 30%) | -39% (178, 27%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 151243. Outcomes:

- missed_window: 95519
- low_liquidity: 27390
- proven_liquidity_gone: 12869
- no_momentum: 5891
- research_failed: 5070
- simulated failed buy: 2020
- proven_low_volume: 1925
- proven_price_collapsed_or_parabolic: 207
- proven: 178
- proven_no_uptrend: 88
- dip: 56
- research_passed: 30

Warning: 1250 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
