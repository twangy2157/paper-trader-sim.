# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-26T13:40:28Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 13. Pools on watchlist: 35.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 6792 | 14% | -58.9% | -60 to -57 | -400761 |
| all momentum | 6830 | 14% | -58.7% | -60 to -57 | -401529 |
| control | 7485 | 7% | -18.7% | -20 to -18 | -140633 |
| dip buy | 68 | 26% | -12.6% | -26 to 1 | -863 |
| proven pools | 255 | 25% | -41.7% | -48 to -35 | -10650 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -59% (6809, 14%) | -19% (7485, 7%) | -13% (68, 26%) | -42% (255, 25%) |
| wide_sl50_tp100 | -59% (6809, 15%) | -19% (7485, 8%) | -11% (68, 31%) | -42% (255, 25%) |
| sl30_tp50 | -62% (6809, 15%) | -19% (7485, 8%) | -16% (68, 34%) | -42% (255, 26%) |
| sl50_tp50 | -61% (6809, 17%) | -19% (7485, 8%) | -15% (68, 38%) | -42% (255, 27%) |
| no_stop_tp100 | -59% (6809, 15%) | -19% (7485, 8%) | -12% (68, 31%) | -43% (255, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 196528. Outcomes:

- missed_window: 121582
- low_liquidity: 37366
- proven_liquidity_gone: 17534
- no_momentum: 7534
- research_failed: 6799
- simulated failed buy: 2587
- proven_low_volume: 2385
- proven_price_collapsed_or_parabolic: 259
- proven: 256
- proven_no_uptrend: 120
- dip: 68
- research_passed: 38

Warning: 1566 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
