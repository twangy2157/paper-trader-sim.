# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-26T21:47:39Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 11. Pools on watchlist: 43.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 6849 | 14% | -58.7% | -60 to -57 | -402450 |
| all momentum | 6887 | 14% | -58.5% | -60 to -57 | -403218 |
| control | 7517 | 7% | -18.7% | -20 to -18 | -141195 |
| dip buy | 68 | 26% | -12.6% | -26 to 1 | -863 |
| proven pools | 258 | 25% | -41.8% | -49 to -35 | -10811 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -59% (6866, 14%) | -19% (7517, 7%) | -13% (68, 26%) | -42% (258, 25%) |
| wide_sl50_tp100 | -58% (6866, 15%) | -19% (7517, 8%) | -11% (68, 31%) | -42% (258, 26%) |
| sl30_tp50 | -61% (6866, 15%) | -19% (7517, 8%) | -16% (68, 34%) | -42% (258, 26%) |
| sl50_tp50 | -61% (6866, 17%) | -19% (7517, 8%) | -15% (68, 38%) | -43% (258, 27%) |
| no_stop_tp100 | -58% (6866, 15%) | -19% (7517, 8%) | -12% (68, 31%) | -43% (258, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 197866. Outcomes:

- missed_window: 122476
- low_liquidity: 37559
- proven_liquidity_gone: 17661
- no_momentum: 7566
- research_failed: 6854
- simulated failed buy: 2605
- proven_low_volume: 2399
- proven_price_collapsed_or_parabolic: 260
- proven: 259
- proven_no_uptrend: 121
- dip: 68
- research_passed: 38

Warning: 1568 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
