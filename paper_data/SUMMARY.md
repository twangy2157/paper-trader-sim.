# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-30T07:30:36Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 19. Pools on watchlist: 43.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 7278 | 14% | -57.6% | -59 to -56 | -419888 |
| all momentum | 7316 | 14% | -57.4% | -59 to -56 | -420656 |
| control | 7874 | 7% | -18.6% | -19 to -18 | -147510 |
| dip buy | 75 | 27% | -11.2% | -25 to 2 | -844 |
| proven pools | 288 | 26% | -42.4% | -49 to -36 | -12239 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -57% (7295, 14%) | -19% (7874, 7%) | -11% (75, 27%) | -42% (288, 26%) |
| wide_sl50_tp100 | -57% (7295, 15%) | -19% (7874, 8%) | -8% (75, 32%) | -43% (288, 27%) |
| sl30_tp50 | -60% (7295, 16%) | -19% (7874, 8%) | -15% (75, 33%) | -43% (288, 26%) |
| sl50_tp50 | -60% (7295, 17%) | -19% (7874, 9%) | -14% (75, 39%) | -43% (288, 27%) |
| no_stop_tp100 | -57% (7295, 15%) | -19% (7874, 8%) | -9% (75, 32%) | -43% (288, 27%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 211174. Outcomes:

- missed_window: 130459
- low_liquidity: 40451
- proven_liquidity_gone: 19033
- no_momentum: 7926
- research_failed: 7288
- simulated failed buy: 2733
- proven_low_volume: 2481
- proven: 289
- proven_price_collapsed_or_parabolic: 276
- proven_no_uptrend: 125
- dip: 75
- research_passed: 38

Warning: 1637 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
