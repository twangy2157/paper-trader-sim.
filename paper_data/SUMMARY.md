# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-24T04:11:51Z. Bankroll cash (research-selected trades): 308.34023255762156. Open positions: 14. Pools on watchlist: 52.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 36 | 28% | -19.1% | -39 to 1 | -692 |
| momentum, not picked | 6448 | 14% | -59.8% | -61 to -58 | -386266 |
| all momentum | 6484 | 14% | -59.6% | -61 to -58 | -386958 |
| control | 7201 | 7% | -18.9% | -20 to -18 | -136529 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 232 | 25% | -40.6% | -48 to -34 | -9442 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6463, 14%) | -19% (7201, 7%) | -14% (67, 25%) | -41% (232, 25%) |
| wide_sl50_tp100 | -59% (6463, 15%) | -19% (7201, 7%) | -12% (67, 30%) | -41% (232, 25%) |
| sl30_tp50 | -62% (6463, 16%) | -19% (7201, 8%) | -17% (67, 33%) | -41% (232, 26%) |
| sl50_tp50 | -62% (6463, 17%) | -19% (7201, 8%) | -16% (67, 37%) | -41% (232, 27%) |
| no_stop_tp100 | -60% (6463, 15%) | -19% (7201, 8%) | -13% (67, 30%) | -42% (232, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 186549. Outcomes:

- missed_window: 115275
- low_liquidity: 35520
- proven_liquidity_gone: 16582
- no_momentum: 7251
- research_failed: 6456
- simulated failed buy: 2494
- proven_low_volume: 2280
- proven_price_collapsed_or_parabolic: 246
- proven: 232
- proven_no_uptrend: 110
- dip: 67
- research_passed: 36

Warning: 1508 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
