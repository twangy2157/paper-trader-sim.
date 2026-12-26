# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-26T09:48:56Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 17. Pools on watchlist: 54.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 6767 | 13% | -59.0% | -60 to -57 | -400131 |
| all momentum | 6805 | 14% | -58.8% | -60 to -57 | -400899 |
| control | 7467 | 7% | -18.7% | -20 to -18 | -140340 |
| dip buy | 68 | 26% | -12.6% | -26 to 1 | -863 |
| proven pools | 250 | 26% | -41.3% | -48 to -34 | -10339 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -59% (6784, 14%) | -19% (7467, 7%) | -13% (68, 26%) | -41% (250, 26%) |
| wide_sl50_tp100 | -59% (6784, 15%) | -19% (7467, 8%) | -11% (68, 31%) | -42% (250, 26%) |
| sl30_tp50 | -62% (6784, 15%) | -19% (7467, 8%) | -16% (68, 34%) | -42% (250, 26%) |
| sl50_tp50 | -61% (6784, 17%) | -19% (7467, 8%) | -15% (68, 38%) | -42% (250, 27%) |
| no_stop_tp100 | -59% (6784, 15%) | -19% (7467, 8%) | -12% (68, 31%) | -42% (250, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 196002. Outcomes:

- missed_window: 121261
- low_liquidity: 37288
- proven_liquidity_gone: 17471
- no_momentum: 7517
- research_failed: 6775
- simulated failed buy: 2583
- proven_low_volume: 2373
- proven_price_collapsed_or_parabolic: 257
- proven: 253
- proven_no_uptrend: 118
- dip: 68
- research_passed: 38

Warning: 1563 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
