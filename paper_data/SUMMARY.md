# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-24T01:18:01Z. Bankroll cash (research-selected trades): 308.34023255762156. Open positions: 18. Pools on watchlist: 46.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 36 | 28% | -19.1% | -39 to 1 | -692 |
| momentum, not picked | 6423 | 14% | -59.9% | -61 to -58 | -385160 |
| all momentum | 6459 | 14% | -59.6% | -61 to -58 | -385852 |
| control | 7181 | 7% | -18.9% | -20 to -18 | -136165 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 230 | 25% | -40.4% | -48 to -33 | -9310 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6438, 14%) | -19% (7181, 7%) | -14% (67, 25%) | -40% (230, 25%) |
| wide_sl50_tp100 | -60% (6438, 15%) | -19% (7181, 7%) | -12% (67, 30%) | -41% (230, 26%) |
| sl30_tp50 | -62% (6438, 15%) | -19% (7181, 8%) | -17% (67, 33%) | -40% (230, 26%) |
| sl50_tp50 | -62% (6438, 17%) | -19% (7181, 8%) | -16% (67, 37%) | -41% (230, 27%) |
| no_stop_tp100 | -60% (6438, 15%) | -19% (7181, 8%) | -13% (67, 30%) | -41% (230, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 185888. Outcomes:

- missed_window: 114919
- low_liquidity: 35347
- proven_liquidity_gone: 16504
- no_momentum: 7232
- research_failed: 6432
- simulated failed buy: 2491
- proven_low_volume: 2273
- proven_price_collapsed_or_parabolic: 245
- proven: 232
- proven_no_uptrend: 110
- dip: 67
- research_passed: 36

Warning: 1503 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
