# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-24T03:50:35Z. Bankroll cash (research-selected trades): 308.34023255762156. Open positions: 20. Pools on watchlist: 62.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 36 | 28% | -19.1% | -39 to 1 | -692 |
| momentum, not picked | 6445 | 14% | -59.8% | -61 to -58 | -386122 |
| all momentum | 6481 | 14% | -59.6% | -61 to -58 | -386813 |
| control | 7197 | 7% | -18.9% | -20 to -18 | -136405 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 230 | 25% | -40.4% | -48 to -33 | -9310 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6460, 14%) | -19% (7197, 7%) | -14% (67, 25%) | -40% (230, 25%) |
| wide_sl50_tp100 | -59% (6460, 15%) | -19% (7197, 7%) | -12% (67, 30%) | -41% (230, 26%) |
| sl30_tp50 | -62% (6460, 16%) | -19% (7197, 8%) | -17% (67, 33%) | -40% (230, 26%) |
| sl50_tp50 | -62% (6460, 17%) | -19% (7197, 8%) | -16% (67, 37%) | -41% (230, 27%) |
| no_stop_tp100 | -60% (6460, 15%) | -19% (7197, 8%) | -13% (67, 30%) | -41% (230, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 186446. Outcomes:

- missed_window: 115204
- low_liquidity: 35506
- proven_liquidity_gone: 16570
- no_momentum: 7249
- research_failed: 6455
- simulated failed buy: 2493
- proven_low_volume: 2278
- proven_price_collapsed_or_parabolic: 246
- proven: 232
- proven_no_uptrend: 110
- dip: 67
- research_passed: 36

Warning: 1507 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
