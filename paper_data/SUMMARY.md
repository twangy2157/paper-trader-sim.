# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-28T19:30:30Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 17. Pools on watchlist: 58.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 7107 | 14% | -57.8% | -59 to -56 | -411259 |
| all momentum | 7145 | 14% | -57.6% | -59 to -56 | -412027 |
| control | 7738 | 7% | -18.6% | -19 to -18 | -144631 |
| dip buy | 74 | 27% | -10.8% | -24 to 3 | -805 |
| proven pools | 278 | 26% | -42.3% | -49 to -36 | -11791 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -58% (7124, 14%) | -19% (7738, 7%) | -11% (74, 27%) | -42% (278, 26%) |
| wide_sl50_tp100 | -57% (7124, 15%) | -19% (7738, 8%) | -8% (74, 32%) | -43% (278, 26%) |
| sl30_tp50 | -60% (7124, 15%) | -19% (7738, 8%) | -15% (74, 34%) | -43% (278, 26%) |
| sl50_tp50 | -60% (7124, 17%) | -19% (7738, 8%) | -14% (74, 39%) | -43% (278, 27%) |
| no_stop_tp100 | -57% (7124, 15%) | -19% (7738, 8%) | -9% (74, 32%) | -43% (278, 27%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 205579. Outcomes:

- missed_window: 126993
- low_liquidity: 39229
- proven_liquidity_gone: 18524
- no_momentum: 7789
- research_failed: 7117
- simulated failed buy: 2692
- proven_low_volume: 2453
- proven: 278
- proven_price_collapsed_or_parabolic: 270
- proven_no_uptrend: 122
- dip: 74
- research_passed: 38

Warning: 1614 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
