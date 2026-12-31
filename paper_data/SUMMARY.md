# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-31T07:38:39Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 16. Pools on watchlist: 76.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 7386 | 14% | -57.5% | -59 to -56 | -425705 |
| all momentum | 7424 | 14% | -57.4% | -59 to -56 | -426473 |
| control | 7996 | 7% | -18.6% | -19 to -18 | -149791 |
| dip buy | 76 | 26% | -12.4% | -26 to 1 | -945 |
| proven pools | 295 | 27% | -42.1% | -49 to -35 | -12454 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -57% (7403, 14%) | -19% (7996, 7%) | -12% (76, 26%) | -42% (295, 27%) |
| wide_sl50_tp100 | -57% (7403, 15%) | -19% (7996, 8%) | -10% (76, 32%) | -43% (295, 27%) |
| sl30_tp50 | -60% (7403, 16%) | -19% (7996, 8%) | -17% (76, 33%) | -43% (295, 27%) |
| sl50_tp50 | -60% (7403, 17%) | -19% (7996, 8%) | -15% (76, 38%) | -43% (295, 28%) |
| no_stop_tp100 | -57% (7403, 15%) | -19% (7996, 8%) | -10% (76, 32%) | -42% (295, 28%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 216931. Outcomes:

- missed_window: 134345
- low_liquidity: 41543
- proven_liquidity_gone: 19487
- no_momentum: 8046
- research_failed: 7396
- simulated failed buy: 2775
- proven_low_volume: 2522
- proven: 295
- proven_price_collapsed_or_parabolic: 282
- proven_no_uptrend: 126
- dip: 76
- research_passed: 38

Warning: 1666 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
