# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-23T09:06:53Z. Bankroll cash (research-selected trades): 308.34023255762156. Open positions: 16. Pools on watchlist: 58.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 36 | 28% | -19.1% | -39 to 1 | -692 |
| momentum, not picked | 6338 | 14% | -59.8% | -61 to -58 | -379777 |
| all momentum | 6374 | 14% | -59.6% | -61 to -58 | -380468 |
| control | 7114 | 7% | -18.9% | -20 to -18 | -135289 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 228 | 25% | -40.1% | -47 to -33 | -9169 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6353, 14%) | -19% (7114, 7%) | -14% (67, 25%) | -40% (228, 25%) |
| wide_sl50_tp100 | -59% (6353, 15%) | -19% (7114, 7%) | -12% (67, 30%) | -41% (228, 26%) |
| sl30_tp50 | -62% (6353, 16%) | -19% (7114, 8%) | -17% (67, 33%) | -40% (228, 26%) |
| sl50_tp50 | -62% (6353, 17%) | -19% (7114, 8%) | -16% (67, 37%) | -41% (228, 26%) |
| no_stop_tp100 | -60% (6353, 15%) | -19% (7114, 8%) | -13% (67, 30%) | -41% (228, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 183171. Outcomes:

- missed_window: 113299
- low_liquidity: 34748
- proven_liquidity_gone: 16217
- no_momentum: 7166
- research_failed: 6344
- simulated failed buy: 2460
- proven_low_volume: 2253
- proven_price_collapsed_or_parabolic: 241
- proven: 230
- proven_no_uptrend: 110
- dip: 67
- research_passed: 36

Warning: 1487 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
