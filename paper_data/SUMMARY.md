# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-20T08:01:16Z. Bankroll cash (research-selected trades): 353.50631581004126. Open positions: 21. Pools on watchlist: 33.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 35 | 29% | -18.3% | -38 to 1 | -646 |
| momentum, not picked | 5992 | 14% | -60.4% | -62 to -59 | -362564 |
| all momentum | 6027 | 14% | -60.2% | -62 to -58 | -363210 |
| control | 6706 | 7% | -19.0% | -20 to -18 | -128292 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 211 | 26% | -39.7% | -47 to -32 | -8392 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6006, 14%) | -19% (6706, 7%) | -14% (67, 25%) | -40% (211, 26%) |
| wide_sl50_tp100 | -60% (6006, 15%) | -19% (6706, 7%) | -12% (67, 30%) | -40% (211, 26%) |
| sl30_tp50 | -63% (6006, 15%) | -19% (6706, 8%) | -17% (67, 33%) | -40% (211, 26%) |
| sl50_tp50 | -63% (6006, 17%) | -19% (6706, 8%) | -16% (67, 37%) | -40% (211, 27%) |
| no_stop_tp100 | -60% (6006, 15%) | -19% (6706, 7%) | -13% (67, 30%) | -40% (211, 27%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 172868. Outcomes:

- missed_window: 107651
- low_liquidity: 32252
- proven_liquidity_gone: 15066
- no_momentum: 6759
- research_failed: 6003
- simulated failed buy: 2334
- proven_low_volume: 2158
- proven_price_collapsed_or_parabolic: 230
- proven: 212
- proven_no_uptrend: 101
- dip: 67
- research_passed: 35

Warning: 1409 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
