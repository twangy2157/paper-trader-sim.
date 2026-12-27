# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-27T07:36:30Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 23. Pools on watchlist: 49.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 6933 | 13% | -58.3% | -60 to -57 | -404596 |
| all momentum | 6971 | 14% | -58.1% | -60 to -57 | -405364 |
| control | 7550 | 7% | -18.7% | -20 to -18 | -141649 |
| dip buy | 70 | 29% | -9.8% | -23 to 4 | -689 |
| proven pools | 263 | 25% | -42.4% | -49 to -36 | -11175 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -58% (6950, 14%) | -19% (7550, 7%) | -10% (70, 29%) | -42% (263, 25%) |
| wide_sl50_tp100 | -58% (6950, 15%) | -19% (7550, 8%) | -8% (70, 33%) | -43% (263, 25%) |
| sl30_tp50 | -61% (6950, 15%) | -19% (7550, 8%) | -14% (70, 36%) | -43% (263, 25%) |
| sl50_tp50 | -61% (6950, 17%) | -19% (7550, 8%) | -14% (70, 40%) | -43% (263, 26%) |
| no_stop_tp100 | -58% (6950, 15%) | -19% (7550, 8%) | -9% (70, 33%) | -43% (263, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 199670. Outcomes:

- missed_window: 123532
- low_liquidity: 37912
- proven_liquidity_gone: 17864
- no_momentum: 7606
- research_failed: 6943
- simulated failed buy: 2631
- proven_low_volume: 2423
- proven_price_collapsed_or_parabolic: 265
- proven: 264
- proven_no_uptrend: 122
- dip: 70
- research_passed: 38

Warning: 1574 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
