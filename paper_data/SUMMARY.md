# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-26T08:33:30Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 25. Pools on watchlist: 30.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 6754 | 14% | -59.1% | -60 to -57 | -399559 |
| all momentum | 6792 | 14% | -58.9% | -60 to -57 | -400327 |
| control | 7453 | 7% | -18.7% | -20 to -18 | -140094 |
| dip buy | 68 | 26% | -12.6% | -26 to 1 | -863 |
| proven pools | 248 | 25% | -41.5% | -48 to -35 | -10317 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -59% (6771, 14%) | -19% (7453, 7%) | -13% (68, 26%) | -42% (248, 25%) |
| wide_sl50_tp100 | -59% (6771, 15%) | -19% (7453, 8%) | -11% (68, 31%) | -42% (248, 26%) |
| sl30_tp50 | -62% (6771, 15%) | -19% (7453, 8%) | -16% (68, 34%) | -42% (248, 26%) |
| sl50_tp50 | -61% (6771, 17%) | -19% (7453, 8%) | -15% (68, 38%) | -42% (248, 27%) |
| no_stop_tp100 | -59% (6771, 15%) | -19% (7453, 8%) | -12% (68, 31%) | -43% (248, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 195752. Outcomes:

- missed_window: 121113
- low_liquidity: 37245
- proven_liquidity_gone: 17445
- no_momentum: 7508
- research_failed: 6765
- simulated failed buy: 2577
- proven_low_volume: 2368
- proven_price_collapsed_or_parabolic: 256
- proven: 251
- proven_no_uptrend: 118
- dip: 68
- research_passed: 38

Warning: 1560 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
