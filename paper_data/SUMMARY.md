# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-27T18:36:43Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 12. Pools on watchlist: 56.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 7008 | 14% | -57.9% | -59 to -57 | -406663 |
| all momentum | 7046 | 14% | -57.7% | -59 to -56 | -407431 |
| control | 7629 | 7% | -18.6% | -19 to -18 | -142584 |
| dip buy | 71 | 28% | -10.2% | -25 to 4 | -727 |
| proven pools | 269 | 25% | -42.2% | -49 to -36 | -11380 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -58% (7025, 14%) | -19% (7629, 7%) | -10% (71, 28%) | -42% (269, 25%) |
| wide_sl50_tp100 | -58% (7025, 15%) | -19% (7629, 8%) | -8% (71, 32%) | -43% (269, 26%) |
| sl30_tp50 | -61% (7025, 15%) | -19% (7629, 8%) | -15% (71, 35%) | -43% (269, 26%) |
| sl50_tp50 | -60% (7025, 17%) | -19% (7629, 9%) | -14% (71, 39%) | -43% (269, 27%) |
| no_stop_tp100 | -58% (7025, 15%) | -19% (7629, 8%) | -9% (71, 32%) | -43% (269, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 201938. Outcomes:

- missed_window: 124891
- low_liquidity: 38373
- proven_liquidity_gone: 18127
- no_momentum: 7676
- research_failed: 7015
- simulated failed buy: 2651
- proven_low_volume: 2435
- proven: 271
- proven_price_collapsed_or_parabolic: 268
- proven_no_uptrend: 122
- dip: 71
- research_passed: 38

Warning: 1587 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
