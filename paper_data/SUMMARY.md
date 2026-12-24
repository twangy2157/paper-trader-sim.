# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-24T10:09:55Z. Bankroll cash (research-selected trades): 308.34023255762156. Open positions: 18. Pools on watchlist: 73.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 36 | 28% | -19.1% | -39 to 1 | -692 |
| momentum, not picked | 6477 | 14% | -59.7% | -61 to -58 | -387464 |
| all momentum | 6513 | 14% | -59.5% | -61 to -58 | -388156 |
| control | 7239 | 7% | -18.8% | -20 to -18 | -136655 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 232 | 25% | -40.6% | -48 to -34 | -9443 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6492, 14%) | -19% (7239, 7%) | -14% (67, 25%) | -41% (232, 25%) |
| wide_sl50_tp100 | -59% (6492, 15%) | -19% (7239, 8%) | -12% (67, 30%) | -41% (232, 25%) |
| sl30_tp50 | -62% (6492, 16%) | -19% (7239, 8%) | -17% (67, 33%) | -41% (232, 26%) |
| sl50_tp50 | -62% (6492, 17%) | -19% (7239, 8%) | -16% (67, 37%) | -41% (232, 27%) |
| no_stop_tp100 | -59% (6492, 15%) | -19% (7239, 8%) | -13% (67, 30%) | -42% (232, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 187805. Outcomes:

- missed_window: 116017
- low_liquidity: 35809
- proven_liquidity_gone: 16711
- no_momentum: 7295
- research_failed: 6483
- simulated failed buy: 2506
- proven_low_volume: 2290
- proven_price_collapsed_or_parabolic: 247
- proven: 232
- proven_no_uptrend: 112
- dip: 67
- research_passed: 36

Warning: 1516 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
