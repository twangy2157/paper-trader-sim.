# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-26T17:31:36Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 19. Pools on watchlist: 59.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 6832 | 14% | -58.8% | -60 to -57 | -402122 |
| all momentum | 6870 | 14% | -58.6% | -60 to -57 | -402889 |
| control | 7510 | 7% | -18.7% | -20 to -18 | -141154 |
| dip buy | 68 | 26% | -12.6% | -26 to 1 | -863 |
| proven pools | 257 | 25% | -41.6% | -48 to -35 | -10710 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -59% (6849, 14%) | -19% (7510, 7%) | -13% (68, 26%) | -42% (257, 25%) |
| wide_sl50_tp100 | -58% (6849, 15%) | -19% (7510, 8%) | -11% (68, 31%) | -42% (257, 26%) |
| sl30_tp50 | -61% (6849, 15%) | -19% (7510, 8%) | -16% (68, 34%) | -42% (257, 26%) |
| sl50_tp50 | -61% (6849, 17%) | -19% (7510, 8%) | -15% (68, 38%) | -42% (257, 27%) |
| no_stop_tp100 | -58% (6849, 15%) | -19% (7510, 8%) | -12% (68, 31%) | -43% (257, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 197531. Outcomes:

- missed_window: 122230
- low_liquidity: 37527
- proven_liquidity_gone: 17626
- no_momentum: 7558
- research_failed: 6846
- simulated failed buy: 2602
- proven_low_volume: 2397
- proven_price_collapsed_or_parabolic: 260
- proven: 258
- proven_no_uptrend: 121
- dip: 68
- research_passed: 38

Warning: 1568 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
