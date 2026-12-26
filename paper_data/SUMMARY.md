# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-26T10:32:31Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 33. Pools on watchlist: 40.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 6771 | 13% | -59.0% | -60 to -57 | -400282 |
| all momentum | 6809 | 14% | -58.8% | -60 to -57 | -401050 |
| control | 7470 | 7% | -18.7% | -19 to -18 | -140346 |
| dip buy | 68 | 26% | -12.6% | -26 to 1 | -863 |
| proven pools | 250 | 26% | -41.3% | -48 to -34 | -10339 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -59% (6788, 14%) | -19% (7470, 7%) | -13% (68, 26%) | -41% (250, 26%) |
| wide_sl50_tp100 | -59% (6788, 15%) | -19% (7470, 8%) | -11% (68, 31%) | -42% (250, 26%) |
| sl30_tp50 | -62% (6788, 15%) | -19% (7470, 8%) | -16% (68, 34%) | -42% (250, 26%) |
| sl50_tp50 | -61% (6788, 17%) | -19% (7470, 8%) | -15% (68, 38%) | -42% (250, 27%) |
| no_stop_tp100 | -59% (6788, 15%) | -19% (7470, 8%) | -12% (68, 31%) | -42% (250, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 196171. Outcomes:

- missed_window: 121351
- low_liquidity: 37321
- proven_liquidity_gone: 17488
- no_momentum: 7527
- research_failed: 6786
- simulated failed buy: 2585
- proven_low_volume: 2376
- proven_price_collapsed_or_parabolic: 258
- proven: 255
- proven_no_uptrend: 118
- dip: 68
- research_passed: 38

Warning: 1564 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
