# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-27T23:50:24Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 16. Pools on watchlist: 47.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 7021 | 14% | -57.9% | -59 to -56 | -407055 |
| all momentum | 7059 | 14% | -57.7% | -59 to -56 | -407823 |
| control | 7639 | 7% | -18.6% | -19 to -18 | -142762 |
| dip buy | 71 | 28% | -10.2% | -25 to 4 | -727 |
| proven pools | 271 | 25% | -42.3% | -49 to -35 | -11484 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -58% (7038, 14%) | -19% (7639, 7%) | -10% (71, 28%) | -42% (271, 25%) |
| wide_sl50_tp100 | -58% (7038, 15%) | -19% (7639, 8%) | -8% (71, 32%) | -43% (271, 25%) |
| sl30_tp50 | -61% (7038, 15%) | -19% (7639, 8%) | -15% (71, 35%) | -43% (271, 26%) |
| sl50_tp50 | -60% (7038, 17%) | -19% (7639, 8%) | -14% (71, 39%) | -43% (271, 27%) |
| no_stop_tp100 | -58% (7038, 15%) | -19% (7639, 8%) | -9% (71, 32%) | -43% (271, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 202423. Outcomes:

- missed_window: 125177
- low_liquidity: 38482
- proven_liquidity_gone: 18184
- no_momentum: 7693
- research_failed: 7026
- simulated failed buy: 2655
- proven_low_volume: 2435
- proven: 271
- proven_price_collapsed_or_parabolic: 268
- proven_no_uptrend: 122
- dip: 72
- research_passed: 38

Warning: 1589 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
