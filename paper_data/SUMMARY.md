# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-10T16:22:32Z. Bankroll cash (research-selected trades): 311.72122454484645. Open positions: 23. Pools on watchlist: 81.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 30 | 27% | -22.8% | -44 to -1 | -688 |
| momentum, not picked | 5084 | 13% | -61.8% | -63 to -60 | -314634 |
| all momentum | 5114 | 13% | -61.6% | -63 to -60 | -315322 |
| control | 5860 | 7% | -19.5% | -20 to -19 | -114681 |
| dip buy | 56 | 27% | -15.3% | -31 to 1 | -859 |
| proven pools | 178 | 26% | -39.1% | -46 to -31 | -6974 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -62% (5093, 13%) | -19% (5860, 7%) | -15% (56, 27%) | -39% (178, 26%) |
| wide_sl50_tp100 | -61% (5093, 14%) | -20% (5860, 7%) | -15% (56, 30%) | -39% (178, 26%) |
| sl30_tp50 | -64% (5093, 15%) | -20% (5860, 8%) | -17% (56, 36%) | -39% (178, 26%) |
| sl50_tp50 | -64% (5093, 16%) | -20% (5860, 8%) | -18% (56, 39%) | -39% (178, 27%) |
| no_stop_tp100 | -61% (5093, 15%) | -20% (5860, 7%) | -16% (56, 30%) | -39% (178, 27%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 151603. Outcomes:

- missed_window: 95698
- low_liquidity: 27502
- proven_liquidity_gone: 12882
- no_momentum: 5915
- research_failed: 5094
- simulated failed buy: 2026
- proven_low_volume: 1925
- proven_price_collapsed_or_parabolic: 207
- proven: 178
- proven_no_uptrend: 88
- dip: 58
- research_passed: 30

Warning: 1254 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
