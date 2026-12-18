# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-18T23:34:26Z. Bankroll cash (research-selected trades): 447.22408457739937. Open positions: 22. Pools on watchlist: 27.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 32 | 31% | -17.1% | -38 to 4 | -553 |
| momentum, not picked | 5791 | 14% | -60.7% | -62 to -59 | -351992 |
| all momentum | 5823 | 14% | -60.5% | -62 to -59 | -352544 |
| control | 6494 | 7% | -19.1% | -20 to -18 | -124721 |
| dip buy | 65 | 26% | -13.4% | -28 to 1 | -877 |
| proven pools | 204 | 24% | -41.5% | -49 to -34 | -8477 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -61% (5802, 14%) | -19% (6494, 7%) | -13% (65, 26%) | -41% (204, 24%) |
| wide_sl50_tp100 | -60% (5802, 15%) | -19% (6494, 7%) | -12% (65, 31%) | -42% (204, 25%) |
| sl30_tp50 | -63% (5802, 15%) | -19% (6494, 8%) | -16% (65, 34%) | -42% (204, 25%) |
| sl50_tp50 | -63% (5802, 17%) | -19% (6494, 8%) | -16% (65, 38%) | -42% (204, 25%) |
| no_stop_tp100 | -60% (5802, 15%) | -20% (6494, 7%) | -13% (65, 31%) | -42% (204, 25%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 167842. Outcomes:

- missed_window: 104999
- low_liquidity: 31101
- proven_liquidity_gone: 14414
- no_momentum: 6549
- research_failed: 5802
- simulated failed buy: 2256
- proven_low_volume: 2100
- proven_price_collapsed_or_parabolic: 223
- proven: 204
- proven_no_uptrend: 97
- dip: 65
- research_passed: 32

Warning: 1372 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
