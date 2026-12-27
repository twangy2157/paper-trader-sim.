# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-27T08:50:37Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 14. Pools on watchlist: 44.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 6945 | 13% | -58.2% | -60 to -57 | -404945 |
| all momentum | 6983 | 14% | -58.0% | -59 to -57 | -405712 |
| control | 7562 | 7% | -18.7% | -19 to -18 | -141736 |
| dip buy | 70 | 29% | -9.8% | -23 to 4 | -689 |
| proven pools | 263 | 25% | -42.4% | -49 to -36 | -11175 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -58% (6962, 14%) | -19% (7562, 7%) | -10% (70, 29%) | -42% (263, 25%) |
| wide_sl50_tp100 | -58% (6962, 15%) | -19% (7562, 8%) | -8% (70, 33%) | -43% (263, 25%) |
| sl30_tp50 | -61% (6962, 15%) | -19% (7562, 8%) | -14% (70, 36%) | -43% (263, 25%) |
| sl50_tp50 | -61% (6962, 17%) | -19% (7562, 9%) | -14% (70, 40%) | -43% (263, 26%) |
| no_stop_tp100 | -58% (6962, 15%) | -19% (7562, 8%) | -9% (70, 33%) | -43% (263, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 199985. Outcomes:

- missed_window: 123736
- low_liquidity: 37959
- proven_liquidity_gone: 17908
- no_momentum: 7610
- research_failed: 6952
- simulated failed buy: 2635
- proven_low_volume: 2424
- proven: 266
- proven_price_collapsed_or_parabolic: 265
- proven_no_uptrend: 122
- dip: 70
- research_passed: 38

Warning: 1576 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
