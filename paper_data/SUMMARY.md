# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-26T13:07:22Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 13. Pools on watchlist: 52.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 6786 | 14% | -58.9% | -60 to -57 | -400423 |
| all momentum | 6824 | 14% | -58.7% | -60 to -57 | -401191 |
| control | 7482 | 7% | -18.7% | -20 to -18 | -140519 |
| dip buy | 68 | 26% | -12.6% | -26 to 1 | -863 |
| proven pools | 253 | 25% | -41.6% | -49 to -35 | -10543 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -59% (6803, 14%) | -19% (7482, 7%) | -13% (68, 26%) | -42% (253, 25%) |
| wide_sl50_tp100 | -59% (6803, 15%) | -19% (7482, 8%) | -11% (68, 31%) | -42% (253, 26%) |
| sl30_tp50 | -62% (6803, 15%) | -19% (7482, 8%) | -16% (68, 34%) | -42% (253, 26%) |
| sl50_tp50 | -61% (6803, 17%) | -19% (7482, 8%) | -15% (68, 38%) | -42% (253, 27%) |
| no_stop_tp100 | -59% (6803, 15%) | -19% (7482, 8%) | -12% (68, 31%) | -43% (253, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 196378. Outcomes:

- missed_window: 121485
- low_liquidity: 37346
- proven_liquidity_gone: 17514
- no_momentum: 7530
- research_failed: 6792
- simulated failed buy: 2586
- proven_low_volume: 2384
- proven_price_collapsed_or_parabolic: 259
- proven: 256
- proven_no_uptrend: 120
- dip: 68
- research_passed: 38

Warning: 1565 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
