# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-31T07:17:43Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 15. Pools on watchlist: 68.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 7385 | 14% | -57.5% | -59 to -56 | -425604 |
| all momentum | 7423 | 14% | -57.4% | -59 to -56 | -426372 |
| control | 7991 | 7% | -18.7% | -19 to -18 | -149762 |
| dip buy | 76 | 26% | -12.4% | -26 to 1 | -945 |
| proven pools | 295 | 27% | -42.1% | -49 to -35 | -12454 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -57% (7402, 14%) | -19% (7991, 7%) | -12% (76, 26%) | -42% (295, 27%) |
| wide_sl50_tp100 | -57% (7402, 15%) | -19% (7991, 8%) | -10% (76, 32%) | -43% (295, 27%) |
| sl30_tp50 | -60% (7402, 16%) | -19% (7991, 8%) | -17% (76, 33%) | -43% (295, 27%) |
| sl50_tp50 | -60% (7402, 17%) | -19% (7991, 8%) | -15% (76, 38%) | -43% (295, 28%) |
| no_stop_tp100 | -57% (7402, 15%) | -19% (7991, 8%) | -10% (76, 32%) | -42% (295, 28%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 216837. Outcomes:

- missed_window: 134285
- low_liquidity: 41524
- proven_liquidity_gone: 19484
- no_momentum: 8042
- research_failed: 7393
- simulated failed buy: 2771
- proven_low_volume: 2521
- proven: 295
- proven_price_collapsed_or_parabolic: 282
- proven_no_uptrend: 126
- dip: 76
- research_passed: 38

Warning: 1662 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
