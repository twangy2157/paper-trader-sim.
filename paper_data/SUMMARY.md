# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-21T18:24:00Z. Bankroll cash (research-selected trades): 308.84023255762156. Open positions: 11. Pools on watchlist: 29.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 36 | 28% | -19.1% | -39 to 1 | -691 |
| momentum, not picked | 6167 | 14% | -60.1% | -62 to -58 | -371058 |
| all momentum | 6203 | 14% | -59.8% | -61 to -58 | -371749 |
| control | 6930 | 7% | -19.0% | -20 to -18 | -132419 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 221 | 25% | -41.0% | -48 to -34 | -9078 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6182, 14%) | -19% (6930, 7%) | -14% (67, 25%) | -41% (221, 25%) |
| wide_sl50_tp100 | -60% (6182, 15%) | -19% (6930, 7%) | -12% (67, 30%) | -41% (221, 25%) |
| sl30_tp50 | -63% (6182, 15%) | -19% (6930, 8%) | -17% (67, 33%) | -41% (221, 25%) |
| sl50_tp50 | -62% (6182, 17%) | -19% (6930, 8%) | -16% (67, 37%) | -42% (221, 26%) |
| no_stop_tp100 | -60% (6182, 15%) | -19% (6930, 8%) | -13% (67, 30%) | -41% (221, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 178034. Outcomes:

- missed_window: 110467
- low_liquidity: 33481
- proven_liquidity_gone: 15667
- no_momentum: 6979
- research_failed: 6172
- simulated failed buy: 2403
- proven_low_volume: 2200
- proven_price_collapsed_or_parabolic: 236
- proven: 222
- proven_no_uptrend: 104
- dip: 67
- research_passed: 36

Warning: 1447 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
