# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-19T00:49:26Z. Bankroll cash (research-selected trades): 447.22408457739937. Open positions: 8. Pools on watchlist: 100.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 32 | 31% | -17.1% | -38 to 4 | -553 |
| momentum, not picked | 5807 | 14% | -60.7% | -62 to -59 | -352795 |
| all momentum | 5839 | 14% | -60.4% | -62 to -59 | -353348 |
| control | 6506 | 7% | -19.1% | -20 to -18 | -125131 |
| dip buy | 65 | 26% | -13.4% | -28 to 1 | -877 |
| proven pools | 204 | 24% | -41.5% | -49 to -34 | -8477 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -61% (5818, 14%) | -19% (6506, 7%) | -13% (65, 26%) | -41% (204, 24%) |
| wide_sl50_tp100 | -60% (5818, 15%) | -19% (6506, 7%) | -12% (65, 31%) | -42% (204, 25%) |
| sl30_tp50 | -63% (5818, 15%) | -19% (6506, 8%) | -16% (65, 34%) | -42% (204, 25%) |
| sl50_tp50 | -63% (5818, 17%) | -19% (6506, 8%) | -16% (65, 38%) | -42% (204, 25%) |
| no_stop_tp100 | -60% (5818, 15%) | -20% (6506, 7%) | -13% (65, 31%) | -42% (204, 25%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 168056. Outcomes:

- missed_window: 105104
- low_liquidity: 31157
- proven_liquidity_gone: 14448
- no_momentum: 6553
- research_failed: 5812
- simulated failed buy: 2260
- proven_low_volume: 2101
- proven_price_collapsed_or_parabolic: 223
- proven: 204
- proven_no_uptrend: 97
- dip: 65
- research_passed: 32

Warning: 1374 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
