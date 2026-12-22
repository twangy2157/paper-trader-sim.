# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-22T03:40:13Z. Bankroll cash (research-selected trades): 308.84023255762156. Open positions: 14. Pools on watchlist: 47.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 36 | 28% | -19.1% | -39 to 1 | -691 |
| momentum, not picked | 6205 | 14% | -60.1% | -62 to -58 | -373331 |
| all momentum | 6241 | 14% | -59.8% | -61 to -58 | -374022 |
| control | 6977 | 7% | -19.0% | -20 to -18 | -133147 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 223 | 25% | -40.9% | -48 to -34 | -9149 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6220, 14%) | -19% (6977, 7%) | -14% (67, 25%) | -41% (223, 25%) |
| wide_sl50_tp100 | -60% (6220, 15%) | -19% (6977, 7%) | -12% (67, 30%) | -41% (223, 26%) |
| sl30_tp50 | -63% (6220, 15%) | -19% (6977, 8%) | -17% (67, 33%) | -41% (223, 26%) |
| sl50_tp50 | -62% (6220, 17%) | -19% (6977, 8%) | -16% (67, 37%) | -42% (223, 26%) |
| no_stop_tp100 | -60% (6220, 15%) | -19% (6977, 8%) | -13% (67, 30%) | -41% (223, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 179173. Outcomes:

- missed_window: 111033
- low_liquidity: 33805
- proven_liquidity_gone: 15806
- no_momentum: 7029
- research_failed: 6211
- simulated failed buy: 2413
- proven_low_volume: 2208
- proven_price_collapsed_or_parabolic: 237
- proven: 223
- proven_no_uptrend: 105
- dip: 67
- research_passed: 36

Warning: 1453 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
