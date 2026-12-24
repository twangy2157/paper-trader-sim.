# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-24T08:55:32Z. Bankroll cash (research-selected trades): 308.34023255762156. Open positions: 13. Pools on watchlist: 51.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 36 | 28% | -19.1% | -39 to 1 | -692 |
| momentum, not picked | 6471 | 14% | -59.8% | -61 to -58 | -387246 |
| all momentum | 6507 | 14% | -59.5% | -61 to -58 | -387937 |
| control | 7228 | 7% | -18.8% | -20 to -18 | -136436 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 232 | 25% | -40.6% | -48 to -34 | -9442 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6486, 14%) | -19% (7228, 7%) | -14% (67, 25%) | -41% (232, 25%) |
| wide_sl50_tp100 | -59% (6486, 15%) | -19% (7228, 8%) | -12% (67, 30%) | -41% (232, 25%) |
| sl30_tp50 | -62% (6486, 16%) | -19% (7228, 8%) | -17% (67, 33%) | -41% (232, 26%) |
| sl50_tp50 | -62% (6486, 17%) | -19% (7228, 8%) | -16% (67, 37%) | -41% (232, 27%) |
| no_stop_tp100 | -59% (6486, 15%) | -19% (7228, 8%) | -13% (67, 30%) | -42% (232, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 187485. Outcomes:

- missed_window: 115831
- low_liquidity: 35726
- proven_liquidity_gone: 16686
- no_momentum: 7281
- research_failed: 6475
- simulated failed buy: 2504
- proven_low_volume: 2288
- proven_price_collapsed_or_parabolic: 247
- proven: 232
- proven_no_uptrend: 112
- dip: 67
- research_passed: 36

Warning: 1515 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
