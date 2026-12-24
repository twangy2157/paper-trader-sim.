# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-24T13:47:55Z. Bankroll cash (research-selected trades): 308.34023255762156. Open positions: 13. Pools on watchlist: 50.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 36 | 28% | -19.1% | -39 to 1 | -692 |
| momentum, not picked | 6488 | 14% | -59.7% | -61 to -58 | -387997 |
| all momentum | 6524 | 14% | -59.5% | -61 to -58 | -388688 |
| control | 7256 | 7% | -18.8% | -20 to -18 | -137011 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 232 | 25% | -40.6% | -48 to -34 | -9443 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6503, 14%) | -19% (7256, 7%) | -14% (67, 25%) | -41% (232, 25%) |
| wide_sl50_tp100 | -59% (6503, 15%) | -19% (7256, 8%) | -12% (67, 30%) | -41% (232, 25%) |
| sl30_tp50 | -62% (6503, 16%) | -19% (7256, 8%) | -17% (67, 33%) | -41% (232, 26%) |
| sl50_tp50 | -62% (6503, 17%) | -19% (7256, 8%) | -16% (67, 37%) | -41% (232, 27%) |
| no_stop_tp100 | -59% (6503, 15%) | -19% (7256, 8%) | -13% (67, 30%) | -42% (232, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 188205. Outcomes:

- missed_window: 116281
- low_liquidity: 35870
- proven_liquidity_gone: 16757
- no_momentum: 7303
- research_failed: 6496
- simulated failed buy: 2509
- proven_low_volume: 2292
- proven_price_collapsed_or_parabolic: 248
- proven: 234
- proven_no_uptrend: 112
- dip: 67
- research_passed: 36

Warning: 1519 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
