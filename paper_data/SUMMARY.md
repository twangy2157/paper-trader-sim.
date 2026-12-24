# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-24T08:02:12Z. Bankroll cash (research-selected trades): 308.34023255762156. Open positions: 14. Pools on watchlist: 49.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 36 | 28% | -19.1% | -39 to 1 | -692 |
| momentum, not picked | 6467 | 14% | -59.8% | -61 to -58 | -387040 |
| all momentum | 6503 | 14% | -59.5% | -61 to -58 | -387732 |
| control | 7220 | 7% | -18.8% | -20 to -18 | -136559 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 232 | 25% | -40.6% | -48 to -34 | -9442 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6482, 14%) | -19% (7220, 7%) | -14% (67, 25%) | -41% (232, 25%) |
| wide_sl50_tp100 | -59% (6482, 15%) | -19% (7220, 8%) | -12% (67, 30%) | -41% (232, 25%) |
| sl30_tp50 | -62% (6482, 16%) | -19% (7220, 8%) | -17% (67, 33%) | -41% (232, 26%) |
| sl50_tp50 | -62% (6482, 17%) | -19% (7220, 8%) | -16% (67, 37%) | -41% (232, 27%) |
| no_stop_tp100 | -59% (6482, 15%) | -19% (7220, 8%) | -13% (67, 30%) | -42% (232, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 187209. Outcomes:

- missed_window: 115658
- low_liquidity: 35671
- proven_liquidity_gone: 16652
- no_momentum: 7272
- research_failed: 6473
- simulated failed buy: 2502
- proven_low_volume: 2288
- proven_price_collapsed_or_parabolic: 247
- proven: 232
- proven_no_uptrend: 111
- dip: 67
- research_passed: 36

Warning: 1514 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
