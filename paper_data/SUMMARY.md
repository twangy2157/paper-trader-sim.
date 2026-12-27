# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-27T02:52:41Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 16. Pools on watchlist: 42.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 6910 | 13% | -58.4% | -60 to -57 | -404021 |
| all momentum | 6948 | 14% | -58.2% | -60 to -57 | -404789 |
| control | 7534 | 7% | -18.7% | -20 to -18 | -141544 |
| dip buy | 68 | 26% | -12.6% | -26 to 1 | -863 |
| proven pools | 260 | 25% | -42.0% | -49 to -35 | -10944 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -58% (6927, 14%) | -19% (7534, 7%) | -13% (68, 26%) | -42% (260, 25%) |
| wide_sl50_tp100 | -58% (6927, 15%) | -19% (7534, 8%) | -11% (68, 31%) | -43% (260, 25%) |
| sl30_tp50 | -61% (6927, 15%) | -19% (7534, 8%) | -16% (68, 34%) | -42% (260, 26%) |
| sl50_tp50 | -61% (6927, 17%) | -19% (7534, 8%) | -15% (68, 38%) | -43% (260, 27%) |
| no_stop_tp100 | -58% (6927, 15%) | -19% (7534, 8%) | -12% (68, 31%) | -43% (260, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 198990. Outcomes:

- missed_window: 123113
- low_liquidity: 37797
- proven_liquidity_gone: 17790
- no_momentum: 7581
- research_failed: 6919
- simulated failed buy: 2622
- proven_low_volume: 2413
- proven_price_collapsed_or_parabolic: 264
- proven: 263
- proven_no_uptrend: 121
- dip: 69
- research_passed: 38

Warning: 1572 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
