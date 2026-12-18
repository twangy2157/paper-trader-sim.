# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-18T22:41:09Z. Bankroll cash (research-selected trades): 447.22408457739937. Open positions: 13. Pools on watchlist: 34.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 32 | 31% | -17.1% | -38 to 4 | -553 |
| momentum, not picked | 5788 | 14% | -60.7% | -62 to -59 | -351784 |
| all momentum | 5820 | 14% | -60.4% | -62 to -59 | -352337 |
| control | 6487 | 7% | -19.1% | -20 to -18 | -124672 |
| dip buy | 65 | 26% | -13.4% | -28 to 1 | -877 |
| proven pools | 204 | 24% | -41.5% | -49 to -34 | -8477 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -61% (5799, 14%) | -19% (6487, 7%) | -13% (65, 26%) | -41% (204, 24%) |
| wide_sl50_tp100 | -60% (5799, 15%) | -19% (6487, 7%) | -12% (65, 31%) | -42% (204, 25%) |
| sl30_tp50 | -63% (5799, 15%) | -19% (6487, 8%) | -16% (65, 34%) | -42% (204, 25%) |
| sl50_tp50 | -63% (5799, 17%) | -19% (6487, 8%) | -16% (65, 38%) | -42% (204, 25%) |
| no_stop_tp100 | -60% (5799, 15%) | -20% (6487, 7%) | -13% (65, 31%) | -42% (204, 25%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 167675. Outcomes:

- missed_window: 104926
- low_liquidity: 31040
- proven_liquidity_gone: 14404
- no_momentum: 6541
- research_failed: 5791
- simulated failed buy: 2253
- proven_low_volume: 2099
- proven_price_collapsed_or_parabolic: 223
- proven: 204
- proven_no_uptrend: 97
- dip: 65
- research_passed: 32

Warning: 1371 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
