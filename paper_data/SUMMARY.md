# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-27T09:22:29Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 28. Pools on watchlist: 51.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 6948 | 13% | -58.2% | -60 to -57 | -404864 |
| all momentum | 6986 | 14% | -58.0% | -60 to -57 | -405632 |
| control | 7562 | 7% | -18.7% | -19 to -18 | -141737 |
| dip buy | 70 | 29% | -9.8% | -23 to 4 | -689 |
| proven pools | 264 | 25% | -42.6% | -49 to -36 | -11275 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -58% (6965, 14%) | -19% (7562, 7%) | -10% (70, 29%) | -43% (264, 25%) |
| wide_sl50_tp100 | -58% (6965, 15%) | -19% (7562, 8%) | -8% (70, 33%) | -43% (264, 25%) |
| sl30_tp50 | -61% (6965, 15%) | -19% (7562, 8%) | -14% (70, 36%) | -43% (264, 25%) |
| sl50_tp50 | -61% (6965, 17%) | -19% (7562, 9%) | -14% (70, 40%) | -43% (264, 26%) |
| no_stop_tp100 | -58% (6965, 15%) | -19% (7562, 8%) | -9% (70, 33%) | -43% (264, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 200097. Outcomes:

- missed_window: 123786
- low_liquidity: 37998
- proven_liquidity_gone: 17911
- no_momentum: 7620
- research_failed: 6960
- simulated failed buy: 2637
- proven_low_volume: 2424
- proven: 266
- proven_price_collapsed_or_parabolic: 265
- proven_no_uptrend: 122
- dip: 70
- research_passed: 38

Warning: 1577 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
