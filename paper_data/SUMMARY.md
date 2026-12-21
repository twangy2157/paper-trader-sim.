# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-21T20:20:13Z. Bankroll cash (research-selected trades): 308.84023255762156. Open positions: 17. Pools on watchlist: 63.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 36 | 28% | -19.1% | -39 to 1 | -691 |
| momentum, not picked | 6181 | 14% | -60.1% | -62 to -59 | -371748 |
| all momentum | 6217 | 14% | -59.8% | -61 to -58 | -372439 |
| control | 6944 | 7% | -19.0% | -20 to -18 | -132790 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 222 | 25% | -41.3% | -48 to -34 | -9178 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6196, 14%) | -19% (6944, 7%) | -14% (67, 25%) | -41% (222, 25%) |
| wide_sl50_tp100 | -60% (6196, 15%) | -19% (6944, 7%) | -12% (67, 30%) | -41% (222, 25%) |
| sl30_tp50 | -63% (6196, 15%) | -19% (6944, 8%) | -17% (67, 33%) | -42% (222, 25%) |
| sl50_tp50 | -62% (6196, 17%) | -19% (6944, 8%) | -16% (67, 37%) | -42% (222, 26%) |
| no_stop_tp100 | -60% (6196, 15%) | -19% (6944, 8%) | -13% (67, 30%) | -42% (222, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 178481. Outcomes:

- missed_window: 110696
- low_liquidity: 33605
- proven_liquidity_gone: 15720
- no_momentum: 6998
- research_failed: 6187
- simulated failed buy: 2407
- proven_low_volume: 2202
- proven_price_collapsed_or_parabolic: 236
- proven: 223
- proven_no_uptrend: 104
- dip: 67
- research_passed: 36

Warning: 1449 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
