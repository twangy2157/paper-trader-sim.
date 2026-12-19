# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-19T02:04:48Z. Bankroll cash (research-selected trades): 347.22408457739937. Open positions: 20. Pools on watchlist: 31.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 32 | 31% | -17.1% | -38 to 4 | -553 |
| momentum, not picked | 5816 | 14% | -60.7% | -62 to -59 | -353334 |
| all momentum | 5848 | 14% | -60.4% | -62 to -59 | -353887 |
| control | 6511 | 7% | -19.1% | -20 to -18 | -125193 |
| dip buy | 66 | 26% | -13.8% | -27 to 1 | -917 |
| proven pools | 204 | 24% | -41.5% | -49 to -34 | -8477 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -61% (5827, 14%) | -19% (6511, 7%) | -14% (66, 26%) | -41% (204, 24%) |
| wide_sl50_tp100 | -60% (5827, 15%) | -19% (6511, 7%) | -12% (66, 30%) | -42% (204, 25%) |
| sl30_tp50 | -63% (5827, 15%) | -19% (6511, 8%) | -17% (66, 33%) | -42% (204, 25%) |
| sl50_tp50 | -63% (5827, 17%) | -19% (6511, 8%) | -16% (66, 38%) | -42% (204, 25%) |
| no_stop_tp100 | -60% (5827, 15%) | -20% (6511, 7%) | -13% (66, 30%) | -42% (204, 25%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 168459. Outcomes:

- missed_window: 105370
- low_liquidity: 31230
- proven_liquidity_gone: 14477
- no_momentum: 6564
- research_failed: 5826
- simulated failed buy: 2266
- proven_low_volume: 2103
- proven_price_collapsed_or_parabolic: 223
- proven: 204
- proven_no_uptrend: 97
- dip: 66
- research_passed: 33

Warning: 1376 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
