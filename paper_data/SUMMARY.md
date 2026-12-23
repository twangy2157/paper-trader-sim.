# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-23T18:02:59Z. Bankroll cash (research-selected trades): 308.34023255762156. Open positions: 18. Pools on watchlist: 58.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 36 | 28% | -19.1% | -39 to 1 | -692 |
| momentum, not picked | 6392 | 14% | -59.8% | -61 to -58 | -382917 |
| all momentum | 6428 | 14% | -59.6% | -61 to -58 | -383608 |
| control | 7165 | 7% | -18.9% | -20 to -18 | -135961 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 230 | 25% | -40.4% | -48 to -33 | -9310 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6407, 14%) | -19% (7165, 7%) | -14% (67, 25%) | -40% (230, 25%) |
| wide_sl50_tp100 | -59% (6407, 15%) | -19% (7165, 7%) | -12% (67, 30%) | -41% (230, 26%) |
| sl30_tp50 | -62% (6407, 16%) | -19% (7165, 8%) | -17% (67, 33%) | -40% (230, 26%) |
| sl50_tp50 | -62% (6407, 17%) | -19% (7165, 8%) | -16% (67, 37%) | -41% (230, 27%) |
| no_stop_tp100 | -60% (6407, 15%) | -19% (7165, 8%) | -13% (67, 30%) | -41% (230, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 184914. Outcomes:

- missed_window: 114348
- low_liquidity: 35109
- proven_liquidity_gone: 16403
- no_momentum: 7217
- research_failed: 6402
- simulated failed buy: 2482
- proven_low_volume: 2267
- proven_price_collapsed_or_parabolic: 243
- proven: 230
- proven_no_uptrend: 110
- dip: 67
- research_passed: 36

Warning: 1500 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
