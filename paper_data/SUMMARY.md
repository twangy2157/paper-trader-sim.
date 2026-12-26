# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-26T12:56:36Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 19. Pools on watchlist: 36.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 6782 | 14% | -59.0% | -60 to -57 | -400419 |
| all momentum | 6820 | 14% | -58.7% | -60 to -57 | -401187 |
| control | 7479 | 7% | -18.7% | -20 to -18 | -140495 |
| dip buy | 68 | 26% | -12.6% | -26 to 1 | -863 |
| proven pools | 253 | 25% | -41.6% | -49 to -35 | -10543 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -59% (6799, 14%) | -19% (7479, 7%) | -13% (68, 26%) | -42% (253, 25%) |
| wide_sl50_tp100 | -59% (6799, 15%) | -19% (7479, 8%) | -11% (68, 31%) | -42% (253, 26%) |
| sl30_tp50 | -62% (6799, 15%) | -19% (7479, 8%) | -16% (68, 34%) | -42% (253, 26%) |
| sl50_tp50 | -61% (6799, 17%) | -19% (7479, 8%) | -15% (68, 38%) | -42% (253, 27%) |
| no_stop_tp100 | -59% (6799, 15%) | -19% (7479, 8%) | -12% (68, 31%) | -43% (253, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 196344. Outcomes:

- missed_window: 121461
- low_liquidity: 37344
- proven_liquidity_gone: 17508
- no_momentum: 7529
- research_failed: 6792
- simulated failed buy: 2586
- proven_low_volume: 2384
- proven_price_collapsed_or_parabolic: 259
- proven: 256
- proven_no_uptrend: 119
- dip: 68
- research_passed: 38

Warning: 1565 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
