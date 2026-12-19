# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-19T01:43:09Z. Bankroll cash (research-selected trades): 347.22408457739937. Open positions: 24. Pools on watchlist: 117.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 32 | 31% | -17.1% | -38 to 4 | -553 |
| momentum, not picked | 5812 | 14% | -60.6% | -62 to -59 | -352933 |
| all momentum | 5844 | 14% | -60.4% | -62 to -59 | -353485 |
| control | 6509 | 7% | -19.1% | -20 to -18 | -125148 |
| dip buy | 65 | 26% | -13.4% | -28 to 1 | -877 |
| proven pools | 204 | 24% | -41.5% | -49 to -34 | -8477 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (5823, 14%) | -19% (6509, 7%) | -13% (65, 26%) | -41% (204, 24%) |
| wide_sl50_tp100 | -60% (5823, 15%) | -19% (6509, 7%) | -12% (65, 31%) | -42% (204, 25%) |
| sl30_tp50 | -63% (5823, 15%) | -19% (6509, 8%) | -16% (65, 34%) | -42% (204, 25%) |
| sl50_tp50 | -63% (5823, 17%) | -19% (6509, 8%) | -16% (65, 38%) | -42% (204, 25%) |
| no_stop_tp100 | -60% (5823, 15%) | -20% (6509, 7%) | -13% (65, 31%) | -42% (204, 25%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 168295. Outcomes:

- missed_window: 105245
- low_liquidity: 31201
- proven_liquidity_gone: 14471
- no_momentum: 6562
- research_failed: 5825
- simulated failed buy: 2265
- proven_low_volume: 2103
- proven_price_collapsed_or_parabolic: 223
- proven: 204
- proven_no_uptrend: 97
- dip: 66
- research_passed: 33

Warning: 1375 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
