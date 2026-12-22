# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-22T18:40:09Z. Bankroll cash (research-selected trades): 308.84023255762156. Open positions: 20. Pools on watchlist: 46.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 36 | 28% | -19.1% | -39 to 1 | -691 |
| momentum, not picked | 6264 | 14% | -60.1% | -62 to -59 | -376920 |
| all momentum | 6300 | 14% | -59.8% | -61 to -58 | -377611 |
| control | 7041 | 7% | -19.0% | -20 to -18 | -134183 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 224 | 25% | -40.9% | -48 to -34 | -9184 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6279, 14%) | -19% (7041, 7%) | -14% (67, 25%) | -41% (224, 25%) |
| wide_sl50_tp100 | -60% (6279, 15%) | -19% (7041, 8%) | -12% (67, 30%) | -41% (224, 25%) |
| sl30_tp50 | -63% (6279, 15%) | -19% (7041, 8%) | -17% (67, 33%) | -41% (224, 25%) |
| sl50_tp50 | -62% (6279, 17%) | -19% (7041, 8%) | -16% (67, 37%) | -42% (224, 26%) |
| no_stop_tp100 | -60% (6279, 15%) | -19% (7041, 8%) | -13% (67, 30%) | -42% (224, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 180691. Outcomes:

- missed_window: 111859
- low_liquidity: 34193
- proven_liquidity_gone: 15939
- no_momentum: 7097
- research_failed: 6271
- simulated failed buy: 2433
- proven_low_volume: 2225
- proven_price_collapsed_or_parabolic: 239
- proven: 225
- proven_no_uptrend: 107
- dip: 67
- research_passed: 36

Warning: 1469 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
