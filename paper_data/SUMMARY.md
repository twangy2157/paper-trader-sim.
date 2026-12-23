# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-23T10:01:32Z. Bankroll cash (research-selected trades): 308.34023255762156. Open positions: 16. Pools on watchlist: 31.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 36 | 28% | -19.1% | -39 to 1 | -692 |
| momentum, not picked | 6344 | 14% | -59.8% | -61 to -58 | -380000 |
| all momentum | 6380 | 14% | -59.6% | -61 to -58 | -380692 |
| control | 7121 | 7% | -18.9% | -20 to -18 | -135382 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 229 | 25% | -40.1% | -47 to -33 | -9210 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6359, 14%) | -19% (7121, 7%) | -14% (67, 25%) | -40% (229, 25%) |
| wide_sl50_tp100 | -59% (6359, 15%) | -19% (7121, 7%) | -12% (67, 30%) | -41% (229, 26%) |
| sl30_tp50 | -62% (6359, 16%) | -19% (7121, 8%) | -17% (67, 33%) | -40% (229, 26%) |
| sl50_tp50 | -62% (6359, 17%) | -19% (7121, 8%) | -16% (67, 37%) | -41% (229, 27%) |
| no_stop_tp100 | -60% (6359, 15%) | -19% (7121, 8%) | -13% (67, 30%) | -41% (229, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 183368. Outcomes:

- missed_window: 113401
- low_liquidity: 34803
- proven_liquidity_gone: 16234
- no_momentum: 7175
- research_failed: 6349
- simulated failed buy: 2468
- proven_low_volume: 2254
- proven_price_collapsed_or_parabolic: 241
- proven: 230
- proven_no_uptrend: 110
- dip: 67
- research_passed: 36

Warning: 1493 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
