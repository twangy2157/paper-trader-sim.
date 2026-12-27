# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-27T10:37:21Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 13. Pools on watchlist: 35.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 6962 | 14% | -58.0% | -59 to -57 | -404741 |
| all momentum | 7000 | 14% | -57.8% | -59 to -56 | -405508 |
| control | 7579 | 7% | -18.6% | -19 to -18 | -141986 |
| dip buy | 70 | 29% | -9.8% | -23 to 4 | -689 |
| proven pools | 264 | 25% | -42.6% | -49 to -36 | -11276 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -58% (6979, 14%) | -19% (7579, 7%) | -10% (70, 29%) | -43% (264, 25%) |
| wide_sl50_tp100 | -58% (6979, 15%) | -19% (7579, 8%) | -8% (70, 33%) | -43% (264, 25%) |
| sl30_tp50 | -61% (6979, 15%) | -19% (7579, 8%) | -14% (70, 36%) | -43% (264, 25%) |
| sl50_tp50 | -60% (6979, 17%) | -19% (7579, 9%) | -14% (70, 40%) | -43% (264, 26%) |
| no_stop_tp100 | -58% (6979, 15%) | -19% (7579, 8%) | -9% (70, 33%) | -43% (264, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 200378. Outcomes:

- missed_window: 123953
- low_liquidity: 38051
- proven_liquidity_gone: 17952
- no_momentum: 7629
- research_failed: 6965
- simulated failed buy: 2638
- proven_low_volume: 2426
- proven: 268
- proven_price_collapsed_or_parabolic: 266
- proven_no_uptrend: 122
- dip: 70
- research_passed: 38

Warning: 1577 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
