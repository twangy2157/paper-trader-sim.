# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-19T00:38:34Z. Bankroll cash (research-selected trades): 447.22408457739937. Open positions: 14. Pools on watchlist: 87.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 32 | 31% | -17.1% | -38 to 4 | -553 |
| momentum, not picked | 5802 | 14% | -60.7% | -62 to -59 | -352706 |
| all momentum | 5834 | 14% | -60.5% | -62 to -59 | -353259 |
| control | 6505 | 7% | -19.1% | -20 to -18 | -125122 |
| dip buy | 65 | 26% | -13.4% | -28 to 1 | -877 |
| proven pools | 204 | 24% | -41.5% | -49 to -34 | -8477 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -61% (5813, 14%) | -19% (6505, 7%) | -13% (65, 26%) | -41% (204, 24%) |
| wide_sl50_tp100 | -60% (5813, 15%) | -19% (6505, 7%) | -12% (65, 31%) | -42% (204, 25%) |
| sl30_tp50 | -63% (5813, 15%) | -19% (6505, 8%) | -16% (65, 34%) | -42% (204, 25%) |
| sl50_tp50 | -63% (5813, 17%) | -19% (6505, 8%) | -16% (65, 38%) | -42% (204, 25%) |
| no_stop_tp100 | -60% (5813, 15%) | -20% (6505, 7%) | -13% (65, 31%) | -42% (204, 25%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 168002. Outcomes:

- missed_window: 105064
- low_liquidity: 31148
- proven_liquidity_gone: 14444
- no_momentum: 6553
- research_failed: 5812
- simulated failed buy: 2259
- proven_low_volume: 2101
- proven_price_collapsed_or_parabolic: 223
- proven: 204
- proven_no_uptrend: 97
- dip: 65
- research_passed: 32

Warning: 1374 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
