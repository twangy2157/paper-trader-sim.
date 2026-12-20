# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-20T10:09:40Z. Bankroll cash (research-selected trades): 353.50631581004126. Open positions: 21. Pools on watchlist: 35.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 35 | 29% | -18.3% | -38 to 1 | -646 |
| momentum, not picked | 6016 | 14% | -60.4% | -62 to -59 | -363769 |
| all momentum | 6051 | 14% | -60.1% | -62 to -58 | -364415 |
| control | 6725 | 7% | -19.0% | -20 to -18 | -128643 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 212 | 25% | -40.0% | -47 to -33 | -8492 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6030, 14%) | -19% (6725, 7%) | -14% (67, 25%) | -40% (212, 25%) |
| wide_sl50_tp100 | -60% (6030, 15%) | -19% (6725, 7%) | -12% (67, 30%) | -40% (212, 26%) |
| sl30_tp50 | -63% (6030, 15%) | -19% (6725, 8%) | -17% (67, 33%) | -40% (212, 26%) |
| sl50_tp50 | -63% (6030, 17%) | -19% (6725, 8%) | -16% (67, 37%) | -41% (212, 26%) |
| no_stop_tp100 | -60% (6030, 15%) | -19% (6725, 7%) | -13% (67, 30%) | -40% (212, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 173276. Outcomes:

- missed_window: 107859
- low_liquidity: 32337
- proven_liquidity_gone: 15126
- no_momentum: 6784
- research_failed: 6022
- simulated failed buy: 2342
- proven_low_volume: 2161
- proven_price_collapsed_or_parabolic: 230
- proven: 212
- proven_no_uptrend: 101
- dip: 67
- research_passed: 35

Warning: 1413 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
