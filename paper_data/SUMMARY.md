# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-27T00:30:41Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 19. Pools on watchlist: 42.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 6879 | 14% | -58.4% | -60 to -57 | -402621 |
| all momentum | 6917 | 14% | -58.2% | -60 to -57 | -403389 |
| control | 7526 | 7% | -18.7% | -20 to -18 | -141302 |
| dip buy | 68 | 26% | -12.6% | -26 to 1 | -863 |
| proven pools | 259 | 25% | -42.0% | -49 to -35 | -10911 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -58% (6896, 14%) | -19% (7526, 7%) | -13% (68, 26%) | -42% (259, 25%) |
| wide_sl50_tp100 | -58% (6896, 15%) | -19% (7526, 8%) | -11% (68, 31%) | -43% (259, 25%) |
| sl30_tp50 | -61% (6896, 15%) | -19% (7526, 8%) | -16% (68, 34%) | -42% (259, 26%) |
| sl50_tp50 | -61% (6896, 17%) | -19% (7526, 8%) | -15% (68, 38%) | -43% (259, 27%) |
| no_stop_tp100 | -58% (6896, 15%) | -19% (7526, 8%) | -12% (68, 31%) | -43% (259, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 198422. Outcomes:

- missed_window: 122767
- low_liquidity: 37687
- proven_liquidity_gone: 17733
- no_momentum: 7574
- research_failed: 6892
- simulated failed buy: 2613
- proven_low_volume: 2405
- proven_price_collapsed_or_parabolic: 263
- proven: 261
- proven_no_uptrend: 121
- dip: 68
- research_passed: 38

Warning: 1570 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
