# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-31T11:12:11Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 11. Pools on watchlist: 54.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 7418 | 14% | -57.5% | -59 to -56 | -427126 |
| all momentum | 7456 | 14% | -57.3% | -59 to -56 | -427894 |
| control | 8022 | 7% | -18.7% | -19 to -18 | -150549 |
| dip buy | 77 | 26% | -12.3% | -26 to 1 | -956 |
| proven pools | 295 | 27% | -42.1% | -49 to -35 | -12454 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -57% (7435, 14%) | -19% (8022, 7%) | -12% (77, 26%) | -42% (295, 27%) |
| wide_sl50_tp100 | -57% (7435, 15%) | -19% (8022, 8%) | -10% (77, 31%) | -43% (295, 27%) |
| sl30_tp50 | -60% (7435, 16%) | -19% (8022, 8%) | -16% (77, 32%) | -43% (295, 27%) |
| sl50_tp50 | -60% (7435, 17%) | -19% (8022, 8%) | -15% (77, 38%) | -43% (295, 28%) |
| no_stop_tp100 | -57% (7435, 15%) | -19% (8022, 8%) | -10% (77, 31%) | -42% (295, 28%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 217697. Outcomes:

- missed_window: 134750
- low_liquidity: 41740
- proven_liquidity_gone: 19583
- no_momentum: 8072
- research_failed: 7422
- simulated failed buy: 2781
- proven_low_volume: 2530
- proven: 296
- proven_price_collapsed_or_parabolic: 282
- proven_no_uptrend: 126
- dip: 77
- research_passed: 38

Warning: 1672 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
