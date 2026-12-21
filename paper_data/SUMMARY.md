# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-21T07:00:39Z. Bankroll cash (research-selected trades): 308.84023255762156. Open positions: 21. Pools on watchlist: 39.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 36 | 28% | -19.1% | -39 to 1 | -691 |
| momentum, not picked | 6110 | 14% | -60.2% | -62 to -59 | -368397 |
| all momentum | 6146 | 14% | -60.0% | -62 to -58 | -369088 |
| control | 6856 | 7% | -19.0% | -20 to -18 | -130960 |
| dip buy | 67 | 25% | -14.1% | -27 to -0 | -951 |
| proven pools | 219 | 25% | -41.5% | -48 to -34 | -9097 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6125, 14%) | -19% (6856, 7%) | -14% (67, 25%) | -41% (219, 25%) |
| wide_sl50_tp100 | -60% (6125, 15%) | -19% (6856, 7%) | -12% (67, 30%) | -42% (219, 25%) |
| sl30_tp50 | -63% (6125, 15%) | -19% (6856, 8%) | -17% (67, 33%) | -42% (219, 25%) |
| sl50_tp50 | -63% (6125, 17%) | -19% (6856, 8%) | -16% (67, 37%) | -42% (219, 26%) |
| no_stop_tp100 | -60% (6125, 15%) | -19% (6856, 8%) | -13% (67, 30%) | -42% (219, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 176407. Outcomes:

- missed_window: 109627
- low_liquidity: 33045
- proven_liquidity_gone: 15467
- no_momentum: 6907
- research_failed: 6122
- simulated failed buy: 2387
- proven_low_volume: 2189
- proven_price_collapsed_or_parabolic: 235
- proven: 221
- proven_no_uptrend: 104
- dip: 67
- research_passed: 36

Warning: 1440 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
