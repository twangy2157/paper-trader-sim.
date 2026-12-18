# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-18T17:53:40Z. Bankroll cash (research-selected trades): 447.22408457739937. Open positions: 21. Pools on watchlist: 59.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 32 | 31% | -17.1% | -38 to 4 | -553 |
| momentum, not picked | 5781 | 14% | -60.8% | -62 to -59 | -351726 |
| all momentum | 5813 | 14% | -60.5% | -62 to -59 | -352279 |
| control | 6472 | 7% | -19.1% | -20 to -18 | -124388 |
| dip buy | 65 | 26% | -13.4% | -28 to 1 | -877 |
| proven pools | 202 | 24% | -41.5% | -49 to -34 | -8406 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -61% (5792, 14%) | -19% (6472, 7%) | -13% (65, 26%) | -42% (202, 24%) |
| wide_sl50_tp100 | -60% (5792, 15%) | -19% (6472, 7%) | -12% (65, 31%) | -42% (202, 24%) |
| sl30_tp50 | -63% (5792, 15%) | -19% (6472, 8%) | -16% (65, 34%) | -42% (202, 24%) |
| sl50_tp50 | -63% (5792, 17%) | -19% (6472, 8%) | -16% (65, 38%) | -42% (202, 25%) |
| no_stop_tp100 | -60% (5792, 15%) | -20% (6472, 7%) | -13% (65, 31%) | -42% (202, 25%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 167403. Outcomes:

- missed_window: 104762
- low_liquidity: 30993
- proven_liquidity_gone: 14371
- no_momentum: 6529
- research_failed: 5787
- simulated failed buy: 2251
- proven_low_volume: 2092
- proven_price_collapsed_or_parabolic: 222
- proven: 204
- proven_no_uptrend: 95
- dip: 65
- research_passed: 32

Warning: 1369 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
