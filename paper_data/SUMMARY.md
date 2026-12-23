# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-23T08:23:38Z. Bankroll cash (research-selected trades): 308.34023255762156. Open positions: 17. Pools on watchlist: 43.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 36 | 28% | -19.1% | -39 to 1 | -692 |
| momentum, not picked | 6331 | 14% | -59.8% | -61 to -58 | -379419 |
| all momentum | 6367 | 14% | -59.6% | -61 to -58 | -380111 |
| control | 7109 | 7% | -18.9% | -20 to -18 | -135262 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 228 | 25% | -40.1% | -47 to -33 | -9169 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6346, 14%) | -19% (7109, 7%) | -14% (67, 25%) | -40% (228, 25%) |
| wide_sl50_tp100 | -59% (6346, 15%) | -19% (7109, 7%) | -12% (67, 30%) | -41% (228, 26%) |
| sl30_tp50 | -62% (6346, 16%) | -19% (7109, 8%) | -17% (67, 33%) | -40% (228, 26%) |
| sl50_tp50 | -62% (6346, 17%) | -19% (7109, 8%) | -16% (67, 37%) | -41% (228, 26%) |
| no_stop_tp100 | -60% (6346, 15%) | -19% (7109, 8%) | -13% (67, 30%) | -41% (228, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 183022. Outcomes:

- missed_window: 113222
- low_liquidity: 34716
- proven_liquidity_gone: 16192
- no_momentum: 7159
- research_failed: 6341
- simulated failed buy: 2457
- proven_low_volume: 2252
- proven_price_collapsed_or_parabolic: 241
- proven: 229
- proven_no_uptrend: 110
- dip: 67
- research_passed: 36

Warning: 1483 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
