# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-18T18:05:09Z. Bankroll cash (research-selected trades): 447.22408457739937. Open positions: 19. Pools on watchlist: 58.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 32 | 31% | -17.1% | -38 to 4 | -553 |
| momentum, not picked | 5783 | 14% | -60.8% | -62 to -59 | -351927 |
| all momentum | 5815 | 14% | -60.5% | -62 to -59 | -352480 |
| control | 6475 | 7% | -19.1% | -20 to -18 | -124406 |
| dip buy | 65 | 26% | -13.4% | -28 to 1 | -877 |
| proven pools | 202 | 24% | -41.5% | -49 to -34 | -8406 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -61% (5794, 14%) | -19% (6475, 7%) | -13% (65, 26%) | -42% (202, 24%) |
| wide_sl50_tp100 | -60% (5794, 15%) | -19% (6475, 7%) | -12% (65, 31%) | -42% (202, 24%) |
| sl30_tp50 | -63% (5794, 15%) | -19% (6475, 8%) | -16% (65, 34%) | -42% (202, 24%) |
| sl50_tp50 | -63% (5794, 17%) | -19% (6475, 8%) | -16% (65, 38%) | -42% (202, 25%) |
| no_stop_tp100 | -60% (5794, 15%) | -20% (6475, 7%) | -13% (65, 31%) | -42% (202, 25%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 167464. Outcomes:

- missed_window: 104801
- low_liquidity: 31003
- proven_liquidity_gone: 14377
- no_momentum: 6531
- research_failed: 5788
- simulated failed buy: 2252
- proven_low_volume: 2092
- proven_price_collapsed_or_parabolic: 222
- proven: 204
- proven_no_uptrend: 97
- dip: 65
- research_passed: 32

Warning: 1370 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
