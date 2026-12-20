# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-20T01:18:13Z. Bankroll cash (research-selected trades): 293.2470205887738. Open positions: 24. Pools on watchlist: 53.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 33 | 30% | -18.2% | -39 to 4 | -607 |
| momentum, not picked | 5955 | 14% | -60.4% | -62 to -59 | -359946 |
| all momentum | 5988 | 14% | -60.1% | -62 to -59 | -360553 |
| control | 6658 | 7% | -19.1% | -20 to -18 | -127850 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 209 | 25% | -40.3% | -48 to -33 | -8431 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (5967, 14%) | -19% (6658, 7%) | -14% (67, 25%) | -40% (209, 25%) |
| wide_sl50_tp100 | -60% (5967, 15%) | -19% (6658, 7%) | -12% (67, 30%) | -40% (209, 25%) |
| sl30_tp50 | -63% (5967, 16%) | -19% (6658, 8%) | -17% (67, 33%) | -41% (209, 25%) |
| sl50_tp50 | -63% (5967, 17%) | -19% (6658, 8%) | -16% (67, 37%) | -41% (209, 26%) |
| no_stop_tp100 | -60% (5967, 15%) | -19% (6658, 7%) | -13% (67, 30%) | -41% (209, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 171867. Outcomes:

- missed_window: 107139
- low_liquidity: 32018
- proven_liquidity_gone: 14936
- no_momentum: 6715
- research_failed: 5963
- simulated failed buy: 2319
- proven_low_volume: 2139
- proven_price_collapsed_or_parabolic: 226
- proven: 211
- proven_no_uptrend: 100
- dip: 67
- research_passed: 34

Warning: 1404 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
