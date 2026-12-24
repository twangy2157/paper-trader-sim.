# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-24T00:12:11Z. Bankroll cash (research-selected trades): 308.34023255762156. Open positions: 12. Pools on watchlist: 38.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 36 | 28% | -19.1% | -39 to 1 | -692 |
| momentum, not picked | 6414 | 14% | -59.8% | -61 to -58 | -384353 |
| all momentum | 6450 | 14% | -59.6% | -61 to -58 | -385045 |
| control | 7177 | 7% | -18.9% | -20 to -18 | -136131 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 230 | 25% | -40.4% | -48 to -33 | -9310 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6429, 14%) | -19% (7177, 7%) | -14% (67, 25%) | -40% (230, 25%) |
| wide_sl50_tp100 | -59% (6429, 15%) | -19% (7177, 7%) | -12% (67, 30%) | -41% (230, 26%) |
| sl30_tp50 | -62% (6429, 16%) | -19% (7177, 8%) | -17% (67, 33%) | -40% (230, 26%) |
| sl50_tp50 | -62% (6429, 17%) | -19% (7177, 8%) | -16% (67, 37%) | -41% (230, 27%) |
| no_stop_tp100 | -60% (6429, 15%) | -19% (7177, 8%) | -13% (67, 30%) | -41% (230, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 185693. Outcomes:

- missed_window: 114843
- low_liquidity: 35268
- proven_liquidity_gone: 16487
- no_momentum: 7225
- research_failed: 6422
- simulated failed buy: 2488
- proven_low_volume: 2273
- proven_price_collapsed_or_parabolic: 244
- proven: 230
- proven_no_uptrend: 110
- dip: 67
- research_passed: 36

Warning: 1503 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
