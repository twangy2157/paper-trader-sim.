# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-27T13:50:13Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 13. Pools on watchlist: 69.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 6969 | 14% | -58.0% | -60 to -57 | -404971 |
| all momentum | 7007 | 14% | -57.8% | -59 to -56 | -405739 |
| control | 7590 | 7% | -18.6% | -20 to -18 | -142152 |
| dip buy | 70 | 29% | -9.8% | -23 to 4 | -689 |
| proven pools | 268 | 25% | -42.4% | -49 to -36 | -11382 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -58% (6986, 14%) | -19% (7590, 7%) | -10% (70, 29%) | -42% (268, 25%) |
| wide_sl50_tp100 | -58% (6986, 15%) | -19% (7590, 8%) | -8% (70, 33%) | -43% (268, 25%) |
| sl30_tp50 | -61% (6986, 15%) | -19% (7590, 8%) | -14% (70, 36%) | -43% (268, 26%) |
| sl50_tp50 | -60% (6986, 17%) | -19% (7590, 9%) | -14% (70, 40%) | -43% (268, 26%) |
| no_stop_tp100 | -58% (6986, 15%) | -19% (7590, 8%) | -9% (70, 33%) | -43% (268, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 200649. Outcomes:

- missed_window: 124098
- low_liquidity: 38106
- proven_liquidity_gone: 17994
- no_momentum: 7639
- research_failed: 6977
- simulated failed buy: 2642
- proven_low_volume: 2429
- proven: 268
- proven_price_collapsed_or_parabolic: 266
- proven_no_uptrend: 122
- dip: 70
- research_passed: 38

Warning: 1581 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
