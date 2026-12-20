# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-20T15:28:45Z. Bankroll cash (research-selected trades): 353.50631581004126. Open positions: 14. Pools on watchlist: 48.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 35 | 29% | -18.3% | -38 to 1 | -646 |
| momentum, not picked | 6040 | 14% | -60.3% | -62 to -59 | -364496 |
| all momentum | 6075 | 14% | -60.0% | -62 to -59 | -365142 |
| control | 6775 | 7% | -19.0% | -20 to -18 | -129493 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 212 | 25% | -40.0% | -47 to -33 | -8492 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6054, 14%) | -19% (6775, 7%) | -14% (67, 25%) | -40% (212, 25%) |
| wide_sl50_tp100 | -60% (6054, 15%) | -19% (6775, 7%) | -12% (67, 30%) | -40% (212, 26%) |
| sl30_tp50 | -63% (6054, 16%) | -19% (6775, 8%) | -17% (67, 33%) | -40% (212, 26%) |
| sl50_tp50 | -63% (6054, 17%) | -19% (6775, 8%) | -16% (67, 37%) | -41% (212, 26%) |
| no_stop_tp100 | -60% (6054, 15%) | -19% (6775, 7%) | -13% (67, 30%) | -40% (212, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 174214. Outcomes:

- missed_window: 108437
- low_liquidity: 32504
- proven_liquidity_gone: 15232
- no_momentum: 6825
- research_failed: 6046
- simulated failed buy: 2355
- proven_low_volume: 2167
- proven_price_collapsed_or_parabolic: 231
- proven: 214
- proven_no_uptrend: 101
- dip: 67
- research_passed: 35

Warning: 1421 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
