# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-10T18:29:37Z. Bankroll cash (research-selected trades): 311.72122454484645. Open positions: 33. Pools on watchlist: 47.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 30 | 27% | -22.8% | -44 to -1 | -688 |
| momentum, not picked | 5098 | 13% | -61.8% | -63 to -60 | -315530 |
| all momentum | 5128 | 13% | -61.6% | -63 to -60 | -316218 |
| control | 5876 | 7% | -19.5% | -20 to -18 | -114945 |
| dip buy | 59 | 27% | -14.0% | -29 to 0 | -829 |
| proven pools | 178 | 26% | -39.1% | -46 to -31 | -6974 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -62% (5107, 13%) | -19% (5876, 7%) | -14% (59, 27%) | -39% (178, 26%) |
| wide_sl50_tp100 | -61% (5107, 14%) | -20% (5876, 7%) | -14% (59, 31%) | -39% (178, 26%) |
| sl30_tp50 | -64% (5107, 15%) | -20% (5876, 8%) | -16% (59, 36%) | -39% (178, 26%) |
| sl50_tp50 | -64% (5107, 16%) | -20% (5876, 8%) | -17% (59, 39%) | -39% (178, 27%) |
| no_stop_tp100 | -61% (5107, 15%) | -20% (5876, 7%) | -15% (59, 31%) | -39% (178, 27%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 152030. Outcomes:

- missed_window: 95918
- low_liquidity: 27602
- proven_liquidity_gone: 12926
- no_momentum: 5933
- research_failed: 5116
- simulated failed buy: 2035
- proven_low_volume: 1933
- proven_price_collapsed_or_parabolic: 209
- proven: 180
- proven_no_uptrend: 89
- dip: 59
- research_passed: 30

Warning: 1257 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
