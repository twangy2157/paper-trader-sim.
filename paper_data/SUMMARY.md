# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-26T09:16:43Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 20. Pools on watchlist: 58.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 6761 | 14% | -59.0% | -61 to -58 | -399814 |
| all momentum | 6799 | 14% | -58.8% | -60 to -57 | -400582 |
| control | 7461 | 7% | -18.7% | -20 to -18 | -140244 |
| dip buy | 68 | 26% | -12.6% | -26 to 1 | -863 |
| proven pools | 249 | 25% | -41.8% | -48 to -35 | -10417 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -59% (6778, 14%) | -19% (7461, 7%) | -13% (68, 26%) | -42% (249, 25%) |
| wide_sl50_tp100 | -59% (6778, 15%) | -19% (7461, 8%) | -11% (68, 31%) | -42% (249, 26%) |
| sl30_tp50 | -62% (6778, 15%) | -19% (7461, 8%) | -16% (68, 34%) | -42% (249, 26%) |
| sl50_tp50 | -61% (6778, 17%) | -19% (7461, 8%) | -15% (68, 38%) | -42% (249, 27%) |
| no_stop_tp100 | -59% (6778, 15%) | -19% (7461, 8%) | -12% (68, 31%) | -43% (249, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 195875. Outcomes:

- missed_window: 121176
- low_liquidity: 37267
- proven_liquidity_gone: 17461
- no_momentum: 7513
- research_failed: 6769
- simulated failed buy: 2583
- proven_low_volume: 2373
- proven_price_collapsed_or_parabolic: 256
- proven: 253
- proven_no_uptrend: 118
- dip: 68
- research_passed: 38

Warning: 1563 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
