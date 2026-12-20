# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-20T14:56:41Z. Bankroll cash (research-selected trades): 353.50631581004126. Open positions: 11. Pools on watchlist: 45.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 35 | 29% | -18.3% | -38 to 1 | -646 |
| momentum, not picked | 6036 | 14% | -60.3% | -62 to -59 | -364341 |
| all momentum | 6071 | 14% | -60.0% | -62 to -58 | -364988 |
| control | 6772 | 7% | -19.0% | -20 to -18 | -129467 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 212 | 25% | -40.0% | -47 to -33 | -8492 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6050, 14%) | -19% (6772, 7%) | -14% (67, 25%) | -40% (212, 25%) |
| wide_sl50_tp100 | -60% (6050, 15%) | -19% (6772, 7%) | -12% (67, 30%) | -40% (212, 26%) |
| sl30_tp50 | -63% (6050, 15%) | -19% (6772, 8%) | -17% (67, 33%) | -40% (212, 26%) |
| sl50_tp50 | -63% (6050, 17%) | -19% (6772, 8%) | -16% (67, 37%) | -41% (212, 26%) |
| no_stop_tp100 | -60% (6050, 15%) | -19% (6772, 7%) | -13% (67, 30%) | -40% (212, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 174097. Outcomes:

- missed_window: 108378
- low_liquidity: 32477
- proven_liquidity_gone: 15213
- no_momentum: 6821
- research_failed: 6041
- simulated failed buy: 2354
- proven_low_volume: 2166
- proven_price_collapsed_or_parabolic: 231
- proven: 213
- proven_no_uptrend: 101
- dip: 67
- research_passed: 35

Warning: 1421 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
