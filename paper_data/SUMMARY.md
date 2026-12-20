# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-20T14:25:28Z. Bankroll cash (research-selected trades): 353.50631581004126. Open positions: 21. Pools on watchlist: 53.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 35 | 29% | -18.3% | -38 to 1 | -646 |
| momentum, not picked | 6034 | 14% | -60.3% | -62 to -59 | -364139 |
| all momentum | 6069 | 14% | -60.0% | -62 to -58 | -364786 |
| control | 6760 | 7% | -19.0% | -20 to -18 | -129328 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 212 | 25% | -40.0% | -47 to -33 | -8492 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6048, 14%) | -19% (6760, 7%) | -14% (67, 25%) | -40% (212, 25%) |
| wide_sl50_tp100 | -60% (6048, 15%) | -19% (6760, 7%) | -12% (67, 30%) | -40% (212, 26%) |
| sl30_tp50 | -63% (6048, 15%) | -19% (6760, 8%) | -17% (67, 33%) | -40% (212, 26%) |
| sl50_tp50 | -63% (6048, 17%) | -19% (6760, 8%) | -16% (67, 37%) | -41% (212, 26%) |
| no_stop_tp100 | -60% (6048, 15%) | -19% (6760, 7%) | -13% (67, 30%) | -40% (212, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 173976. Outcomes:

- missed_window: 108299
- low_liquidity: 32459
- proven_liquidity_gone: 15199
- no_momentum: 6818
- research_failed: 6040
- simulated failed buy: 2351
- proven_low_volume: 2163
- proven_price_collapsed_or_parabolic: 231
- proven: 213
- proven_no_uptrend: 101
- dip: 67
- research_passed: 35

Warning: 1420 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
