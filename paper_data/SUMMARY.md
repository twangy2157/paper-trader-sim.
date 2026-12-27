# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-27T00:52:36Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 14. Pools on watchlist: 40.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 6885 | 14% | -58.4% | -60 to -57 | -403033 |
| all momentum | 6923 | 14% | -58.2% | -60 to -57 | -403801 |
| control | 7528 | 7% | -18.7% | -20 to -18 | -141408 |
| dip buy | 68 | 26% | -12.6% | -26 to 1 | -863 |
| proven pools | 259 | 25% | -42.0% | -49 to -35 | -10911 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -58% (6902, 14%) | -19% (7528, 7%) | -13% (68, 26%) | -42% (259, 25%) |
| wide_sl50_tp100 | -58% (6902, 15%) | -19% (7528, 8%) | -11% (68, 31%) | -43% (259, 25%) |
| sl30_tp50 | -61% (6902, 15%) | -19% (7528, 8%) | -16% (68, 34%) | -42% (259, 26%) |
| sl50_tp50 | -61% (6902, 17%) | -19% (7528, 8%) | -15% (68, 38%) | -43% (259, 27%) |
| no_stop_tp100 | -58% (6902, 15%) | -19% (7528, 8%) | -12% (68, 31%) | -43% (259, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 198512. Outcomes:

- missed_window: 122824
- low_liquidity: 37702
- proven_liquidity_gone: 17746
- no_momentum: 7574
- research_failed: 6895
- simulated failed buy: 2614
- proven_low_volume: 2405
- proven_price_collapsed_or_parabolic: 264
- proven: 261
- proven_no_uptrend: 121
- dip: 68
- research_passed: 38

Warning: 1571 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
