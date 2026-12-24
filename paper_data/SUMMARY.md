# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-24T07:30:01Z. Bankroll cash (research-selected trades): 308.34023255762156. Open positions: 17. Pools on watchlist: 55.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 36 | 28% | -19.1% | -39 to 1 | -692 |
| momentum, not picked | 6459 | 14% | -59.7% | -61 to -58 | -386422 |
| all momentum | 6495 | 14% | -59.5% | -61 to -58 | -387113 |
| control | 7218 | 7% | -18.9% | -20 to -18 | -136736 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 232 | 25% | -40.6% | -48 to -34 | -9442 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6474, 14%) | -19% (7218, 7%) | -14% (67, 25%) | -41% (232, 25%) |
| wide_sl50_tp100 | -59% (6474, 15%) | -19% (7218, 7%) | -12% (67, 30%) | -41% (232, 25%) |
| sl30_tp50 | -62% (6474, 16%) | -19% (7218, 8%) | -17% (67, 33%) | -41% (232, 26%) |
| sl50_tp50 | -62% (6474, 17%) | -19% (7218, 8%) | -16% (67, 37%) | -41% (232, 27%) |
| no_stop_tp100 | -59% (6474, 15%) | -19% (7218, 8%) | -13% (67, 30%) | -42% (232, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 187067. Outcomes:

- missed_window: 115572
- low_liquidity: 35637
- proven_liquidity_gone: 16639
- no_momentum: 7269
- research_failed: 6469
- simulated failed buy: 2500
- proven_low_volume: 2288
- proven_price_collapsed_or_parabolic: 247
- proven: 232
- proven_no_uptrend: 111
- dip: 67
- research_passed: 36

Warning: 1513 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
