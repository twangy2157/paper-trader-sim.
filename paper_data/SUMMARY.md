# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-27T10:58:41Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 18. Pools on watchlist: 28.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 6963 | 13% | -58.0% | -59 to -57 | -404773 |
| all momentum | 7001 | 14% | -57.8% | -59 to -56 | -405541 |
| control | 7581 | 7% | -18.6% | -20 to -18 | -141995 |
| dip buy | 70 | 29% | -9.8% | -23 to 4 | -689 |
| proven pools | 265 | 25% | -42.1% | -49 to -36 | -11182 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -58% (6980, 14%) | -19% (7581, 7%) | -10% (70, 29%) | -42% (265, 25%) |
| wide_sl50_tp100 | -58% (6980, 15%) | -19% (7581, 8%) | -8% (70, 33%) | -43% (265, 25%) |
| sl30_tp50 | -61% (6980, 15%) | -19% (7581, 8%) | -14% (70, 36%) | -43% (265, 26%) |
| sl50_tp50 | -60% (6980, 17%) | -19% (7581, 9%) | -14% (70, 40%) | -43% (265, 26%) |
| no_stop_tp100 | -58% (6980, 15%) | -19% (7581, 8%) | -9% (70, 33%) | -43% (265, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 200446. Outcomes:

- missed_window: 123979
- low_liquidity: 38073
- proven_liquidity_gone: 17961
- no_momentum: 7634
- research_failed: 6969
- simulated failed buy: 2639
- proven_low_volume: 2427
- proven: 268
- proven_price_collapsed_or_parabolic: 266
- proven_no_uptrend: 122
- dip: 70
- research_passed: 38

Warning: 1578 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
