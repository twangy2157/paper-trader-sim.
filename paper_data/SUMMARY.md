# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-27T10:05:35Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 23. Pools on watchlist: 44.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 6956 | 13% | -58.1% | -60 to -57 | -404939 |
| all momentum | 6994 | 14% | -57.9% | -59 to -56 | -405707 |
| control | 7569 | 7% | -18.6% | -20 to -18 | -141809 |
| dip buy | 70 | 29% | -9.8% | -23 to 4 | -689 |
| proven pools | 264 | 25% | -42.6% | -49 to -36 | -11275 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -58% (6973, 14%) | -19% (7569, 7%) | -10% (70, 29%) | -43% (264, 25%) |
| wide_sl50_tp100 | -58% (6973, 15%) | -19% (7569, 8%) | -8% (70, 33%) | -43% (264, 25%) |
| sl30_tp50 | -61% (6973, 15%) | -19% (7569, 8%) | -14% (70, 36%) | -43% (264, 25%) |
| sl50_tp50 | -60% (6973, 17%) | -19% (7569, 9%) | -14% (70, 40%) | -43% (264, 26%) |
| no_stop_tp100 | -58% (6973, 15%) | -19% (7569, 8%) | -9% (70, 33%) | -43% (264, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 200262. Outcomes:

- missed_window: 123880
- low_liquidity: 38034
- proven_liquidity_gone: 17936
- no_momentum: 7625
- research_failed: 6964
- simulated failed buy: 2637
- proven_low_volume: 2424
- proven: 267
- proven_price_collapsed_or_parabolic: 265
- proven_no_uptrend: 122
- dip: 70
- research_passed: 38

Warning: 1577 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
