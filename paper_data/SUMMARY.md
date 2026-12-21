# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-21T19:16:56Z. Bankroll cash (research-selected trades): 308.84023255762156. Open positions: 19. Pools on watchlist: 54.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 36 | 28% | -19.1% | -39 to 1 | -691 |
| momentum, not picked | 6172 | 14% | -60.1% | -62 to -59 | -371228 |
| all momentum | 6208 | 14% | -59.8% | -61 to -58 | -371919 |
| control | 6935 | 7% | -19.0% | -20 to -18 | -132539 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 222 | 25% | -41.3% | -48 to -34 | -9178 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6187, 14%) | -19% (6935, 7%) | -14% (67, 25%) | -41% (222, 25%) |
| wide_sl50_tp100 | -60% (6187, 15%) | -19% (6935, 7%) | -12% (67, 30%) | -41% (222, 25%) |
| sl30_tp50 | -63% (6187, 15%) | -19% (6935, 8%) | -17% (67, 33%) | -42% (222, 25%) |
| sl50_tp50 | -62% (6187, 17%) | -19% (6935, 8%) | -16% (67, 37%) | -42% (222, 26%) |
| no_stop_tp100 | -60% (6187, 15%) | -19% (6935, 8%) | -13% (67, 30%) | -42% (222, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 178215. Outcomes:

- missed_window: 110550
- low_liquidity: 33545
- proven_liquidity_gone: 15681
- no_momentum: 6988
- research_failed: 6181
- simulated failed buy: 2404
- proven_low_volume: 2200
- proven_price_collapsed_or_parabolic: 236
- proven: 223
- proven_no_uptrend: 104
- dip: 67
- research_passed: 36

Warning: 1447 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
