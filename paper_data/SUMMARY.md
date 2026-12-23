# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-23T10:55:41Z. Bankroll cash (research-selected trades): 308.34023255762156. Open positions: 17. Pools on watchlist: 41.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 36 | 28% | -19.1% | -39 to 1 | -692 |
| momentum, not picked | 6349 | 14% | -59.8% | -61 to -58 | -380245 |
| all momentum | 6385 | 14% | -59.6% | -61 to -58 | -380936 |
| control | 7131 | 7% | -18.9% | -20 to -18 | -135413 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 229 | 25% | -40.1% | -47 to -33 | -9210 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6364, 14%) | -19% (7131, 7%) | -14% (67, 25%) | -40% (229, 25%) |
| wide_sl50_tp100 | -59% (6364, 15%) | -19% (7131, 7%) | -12% (67, 30%) | -41% (229, 26%) |
| sl30_tp50 | -62% (6364, 16%) | -19% (7131, 8%) | -17% (67, 33%) | -40% (229, 26%) |
| sl50_tp50 | -62% (6364, 17%) | -19% (7131, 8%) | -16% (67, 37%) | -41% (229, 27%) |
| no_stop_tp100 | -60% (6364, 15%) | -19% (7131, 8%) | -13% (67, 30%) | -41% (229, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 183542. Outcomes:

- missed_window: 113488
- low_liquidity: 34842
- proven_liquidity_gone: 16263
- no_momentum: 7182
- research_failed: 6358
- simulated failed buy: 2470
- proven_low_volume: 2255
- proven_price_collapsed_or_parabolic: 241
- proven: 230
- proven_no_uptrend: 110
- dip: 67
- research_passed: 36

Warning: 1493 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
