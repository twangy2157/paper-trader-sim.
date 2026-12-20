# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-20T15:18:16Z. Bankroll cash (research-selected trades): 353.50631581004126. Open positions: 14. Pools on watchlist: 42.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 35 | 29% | -18.3% | -38 to 1 | -646 |
| momentum, not picked | 6039 | 14% | -60.3% | -62 to -59 | -364449 |
| all momentum | 6074 | 14% | -60.0% | -62 to -59 | -365095 |
| control | 6773 | 7% | -19.0% | -20 to -18 | -129474 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 212 | 25% | -40.0% | -47 to -33 | -8492 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6053, 14%) | -19% (6773, 7%) | -14% (67, 25%) | -40% (212, 25%) |
| wide_sl50_tp100 | -60% (6053, 15%) | -19% (6773, 7%) | -12% (67, 30%) | -40% (212, 26%) |
| sl30_tp50 | -63% (6053, 15%) | -19% (6773, 8%) | -17% (67, 33%) | -40% (212, 26%) |
| sl50_tp50 | -63% (6053, 17%) | -19% (6773, 8%) | -16% (67, 37%) | -41% (212, 26%) |
| no_stop_tp100 | -60% (6053, 15%) | -19% (6773, 7%) | -13% (67, 30%) | -40% (212, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 174174. Outcomes:

- missed_window: 108414
- low_liquidity: 32497
- proven_liquidity_gone: 15225
- no_momentum: 6823
- research_failed: 6045
- simulated failed buy: 2355
- proven_low_volume: 2167
- proven_price_collapsed_or_parabolic: 231
- proven: 214
- proven_no_uptrend: 101
- dip: 67
- research_passed: 35

Warning: 1421 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
