# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-23T07:39:37Z. Bankroll cash (research-selected trades): 308.34023255762156. Open positions: 12. Pools on watchlist: 46.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 36 | 28% | -19.1% | -39 to 1 | -692 |
| momentum, not picked | 6328 | 14% | -59.9% | -61 to -58 | -379503 |
| all momentum | 6364 | 14% | -59.7% | -61 to -58 | -380195 |
| control | 7106 | 7% | -18.9% | -20 to -18 | -135247 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 228 | 25% | -40.1% | -47 to -33 | -9169 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6343, 14%) | -19% (7106, 7%) | -14% (67, 25%) | -40% (228, 25%) |
| wide_sl50_tp100 | -60% (6343, 15%) | -19% (7106, 7%) | -12% (67, 30%) | -41% (228, 26%) |
| sl30_tp50 | -62% (6343, 16%) | -19% (7106, 8%) | -17% (67, 33%) | -40% (228, 26%) |
| sl50_tp50 | -62% (6343, 17%) | -19% (7106, 8%) | -16% (67, 37%) | -41% (228, 26%) |
| no_stop_tp100 | -60% (6343, 15%) | -19% (7106, 8%) | -13% (67, 30%) | -41% (228, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 182867. Outcomes:

- missed_window: 113152
- low_liquidity: 34672
- proven_liquidity_gone: 16167
- no_momentum: 7155
- research_failed: 6334
- simulated failed buy: 2454
- proven_low_volume: 2250
- proven_price_collapsed_or_parabolic: 241
- proven: 229
- proven_no_uptrend: 110
- dip: 67
- research_passed: 36

Warning: 1481 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
