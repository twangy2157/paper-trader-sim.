# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-26T17:42:30Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 16. Pools on watchlist: 67.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 6837 | 14% | -58.7% | -60 to -57 | -402097 |
| all momentum | 6875 | 14% | -58.5% | -60 to -57 | -402865 |
| control | 7511 | 7% | -18.7% | -20 to -18 | -141159 |
| dip buy | 68 | 26% | -12.6% | -26 to 1 | -863 |
| proven pools | 257 | 25% | -41.6% | -48 to -35 | -10710 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -59% (6854, 14%) | -19% (7511, 7%) | -13% (68, 26%) | -42% (257, 25%) |
| wide_sl50_tp100 | -58% (6854, 15%) | -19% (7511, 8%) | -11% (68, 31%) | -42% (257, 26%) |
| sl30_tp50 | -61% (6854, 15%) | -19% (7511, 8%) | -16% (68, 34%) | -42% (257, 26%) |
| sl50_tp50 | -61% (6854, 17%) | -19% (7511, 8%) | -15% (68, 38%) | -42% (257, 27%) |
| no_stop_tp100 | -58% (6854, 15%) | -19% (7511, 8%) | -12% (68, 31%) | -43% (257, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 197582. Outcomes:

- missed_window: 122268
- low_liquidity: 37532
- proven_liquidity_gone: 17631
- no_momentum: 7559
- research_failed: 6848
- simulated failed buy: 2602
- proven_low_volume: 2397
- proven_price_collapsed_or_parabolic: 260
- proven: 258
- proven_no_uptrend: 121
- dip: 68
- research_passed: 38

Warning: 1568 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
