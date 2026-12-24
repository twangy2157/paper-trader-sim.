# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-24T03:07:10Z. Bankroll cash (research-selected trades): 308.34023255762156. Open positions: 23. Pools on watchlist: 50.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 36 | 28% | -19.1% | -39 to 1 | -692 |
| momentum, not picked | 6435 | 14% | -59.8% | -61 to -58 | -385595 |
| all momentum | 6471 | 14% | -59.6% | -61 to -58 | -386287 |
| control | 7193 | 7% | -18.9% | -20 to -18 | -136380 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 230 | 25% | -40.4% | -48 to -33 | -9310 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6450, 14%) | -19% (7193, 7%) | -14% (67, 25%) | -40% (230, 25%) |
| wide_sl50_tp100 | -59% (6450, 15%) | -19% (7193, 7%) | -12% (67, 30%) | -41% (230, 26%) |
| sl30_tp50 | -62% (6450, 16%) | -19% (7193, 8%) | -17% (67, 33%) | -40% (230, 26%) |
| sl50_tp50 | -62% (6450, 17%) | -19% (7193, 8%) | -16% (67, 37%) | -41% (230, 27%) |
| no_stop_tp100 | -60% (6450, 15%) | -19% (7193, 8%) | -13% (67, 30%) | -41% (230, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 186280. Outcomes:

- missed_window: 115106
- low_liquidity: 35478
- proven_liquidity_gone: 16545
- no_momentum: 7245
- research_failed: 6448
- simulated failed buy: 2492
- proven_low_volume: 2276
- proven_price_collapsed_or_parabolic: 245
- proven: 232
- proven_no_uptrend: 110
- dip: 67
- research_passed: 36

Warning: 1506 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
