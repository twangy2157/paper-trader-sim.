# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-21T05:11:55Z. Bankroll cash (research-selected trades): 308.84023255762156. Open positions: 7. Pools on watchlist: 47.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 36 | 28% | -19.1% | -39 to 1 | -691 |
| momentum, not picked | 6102 | 14% | -60.2% | -62 to -59 | -367935 |
| all momentum | 6138 | 14% | -60.0% | -62 to -58 | -368627 |
| control | 6841 | 7% | -19.0% | -20 to -18 | -130663 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 217 | 25% | -41.4% | -49 to -34 | -8993 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6117, 14%) | -19% (6841, 7%) | -14% (67, 25%) | -41% (217, 25%) |
| wide_sl50_tp100 | -60% (6117, 15%) | -19% (6841, 7%) | -12% (67, 30%) | -42% (217, 25%) |
| sl30_tp50 | -63% (6117, 15%) | -19% (6841, 8%) | -17% (67, 33%) | -42% (217, 25%) |
| sl50_tp50 | -63% (6117, 17%) | -19% (6841, 8%) | -16% (67, 37%) | -42% (217, 26%) |
| no_stop_tp100 | -60% (6117, 15%) | -19% (6841, 8%) | -13% (67, 30%) | -42% (217, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 176012. Outcomes:

- missed_window: 109428
- low_liquidity: 32943
- proven_liquidity_gone: 15426
- no_momentum: 6888
- research_failed: 6104
- simulated failed buy: 2382
- proven_low_volume: 2181
- proven_price_collapsed_or_parabolic: 234
- proven: 219
- proven_no_uptrend: 104
- dip: 67
- research_passed: 36

Warning: 1436 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
