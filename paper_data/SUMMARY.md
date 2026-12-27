# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-27T13:07:30Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 13. Pools on watchlist: 33.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 6965 | 14% | -58.0% | -59 to -57 | -404761 |
| all momentum | 7003 | 14% | -57.8% | -59 to -56 | -405529 |
| control | 7584 | 7% | -18.6% | -19 to -18 | -142025 |
| dip buy | 70 | 29% | -9.8% | -23 to 4 | -689 |
| proven pools | 267 | 25% | -42.2% | -49 to -36 | -11282 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -58% (6982, 14%) | -19% (7584, 7%) | -10% (70, 29%) | -42% (267, 25%) |
| wide_sl50_tp100 | -58% (6982, 15%) | -19% (7584, 8%) | -8% (70, 33%) | -43% (267, 25%) |
| sl30_tp50 | -61% (6982, 15%) | -19% (7584, 8%) | -14% (70, 36%) | -43% (267, 26%) |
| sl50_tp50 | -60% (6982, 17%) | -19% (7584, 9%) | -14% (70, 40%) | -43% (267, 27%) |
| no_stop_tp100 | -58% (6982, 15%) | -19% (7584, 8%) | -9% (70, 33%) | -43% (267, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 200484. Outcomes:

- missed_window: 124007
- low_liquidity: 38074
- proven_liquidity_gone: 17968
- no_momentum: 7635
- research_failed: 6970
- simulated failed buy: 2639
- proven_low_volume: 2427
- proven: 268
- proven_price_collapsed_or_parabolic: 266
- proven_no_uptrend: 122
- dip: 70
- research_passed: 38

Warning: 1578 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
