# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-27T17:54:12Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 15. Pools on watchlist: 61.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 7003 | 14% | -58.0% | -59 to -57 | -406448 |
| all momentum | 7041 | 14% | -57.7% | -59 to -56 | -407216 |
| control | 7625 | 7% | -18.6% | -19 to -18 | -142552 |
| dip buy | 71 | 28% | -10.2% | -25 to 4 | -727 |
| proven pools | 268 | 25% | -42.4% | -49 to -36 | -11382 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -58% (7020, 14%) | -19% (7625, 7%) | -10% (71, 28%) | -42% (268, 25%) |
| wide_sl50_tp100 | -58% (7020, 15%) | -19% (7625, 8%) | -8% (71, 32%) | -43% (268, 25%) |
| sl30_tp50 | -61% (7020, 15%) | -19% (7625, 8%) | -15% (71, 35%) | -43% (268, 26%) |
| sl50_tp50 | -60% (7020, 17%) | -19% (7625, 9%) | -14% (71, 39%) | -43% (268, 26%) |
| no_stop_tp100 | -58% (7020, 15%) | -19% (7625, 8%) | -9% (71, 32%) | -43% (268, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 201701. Outcomes:

- missed_window: 124734
- low_liquidity: 38327
- proven_liquidity_gone: 18101
- no_momentum: 7675
- research_failed: 7010
- simulated failed buy: 2650
- proven_low_volume: 2435
- proven: 270
- proven_price_collapsed_or_parabolic: 268
- proven_no_uptrend: 122
- dip: 71
- research_passed: 38

Warning: 1587 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
