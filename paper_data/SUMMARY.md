# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-20T13:32:34Z. Bankroll cash (research-selected trades): 353.50631581004126. Open positions: 24. Pools on watchlist: 49.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 35 | 29% | -18.3% | -38 to 1 | -646 |
| momentum, not picked | 6024 | 14% | -60.3% | -62 to -59 | -363903 |
| all momentum | 6059 | 14% | -60.1% | -62 to -58 | -364550 |
| control | 6750 | 7% | -19.1% | -20 to -18 | -129246 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 212 | 25% | -40.0% | -47 to -33 | -8492 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6038, 14%) | -19% (6750, 7%) | -14% (67, 25%) | -40% (212, 25%) |
| wide_sl50_tp100 | -60% (6038, 15%) | -19% (6750, 7%) | -12% (67, 30%) | -40% (212, 26%) |
| sl30_tp50 | -63% (6038, 15%) | -19% (6750, 8%) | -17% (67, 33%) | -40% (212, 26%) |
| sl50_tp50 | -63% (6038, 17%) | -19% (6750, 8%) | -16% (67, 37%) | -41% (212, 26%) |
| no_stop_tp100 | -60% (6038, 15%) | -19% (6750, 7%) | -13% (67, 30%) | -40% (212, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 173727. Outcomes:

- missed_window: 108128
- low_liquidity: 32417
- proven_liquidity_gone: 15186
- no_momentum: 6808
- research_failed: 6034
- simulated failed buy: 2346
- proven_low_volume: 2162
- proven_price_collapsed_or_parabolic: 231
- proven: 212
- proven_no_uptrend: 101
- dip: 67
- research_passed: 35

Warning: 1415 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
