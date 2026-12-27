# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-27T14:43:30Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 21. Pools on watchlist: 47.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 6975 | 13% | -58.0% | -60 to -57 | -405327 |
| all momentum | 7013 | 14% | -57.8% | -59 to -56 | -406095 |
| control | 7593 | 7% | -18.6% | -19 to -18 | -142172 |
| dip buy | 70 | 29% | -9.8% | -23 to 4 | -689 |
| proven pools | 268 | 25% | -42.4% | -49 to -36 | -11382 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -58% (6992, 14%) | -19% (7593, 7%) | -10% (70, 29%) | -42% (268, 25%) |
| wide_sl50_tp100 | -58% (6992, 15%) | -19% (7593, 8%) | -8% (70, 33%) | -43% (268, 25%) |
| sl30_tp50 | -61% (6992, 15%) | -19% (7593, 8%) | -14% (70, 36%) | -43% (268, 26%) |
| sl50_tp50 | -60% (6992, 17%) | -19% (7593, 9%) | -14% (70, 40%) | -43% (268, 26%) |
| no_stop_tp100 | -58% (6992, 15%) | -19% (7593, 8%) | -9% (70, 33%) | -43% (268, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 200886. Outcomes:

- missed_window: 124233
- low_liquidity: 38164
- proven_liquidity_gone: 18018
- no_momentum: 7645
- research_failed: 6988
- simulated failed buy: 2644
- proven_low_volume: 2430
- proven: 268
- proven_price_collapsed_or_parabolic: 266
- proven_no_uptrend: 122
- dip: 70
- research_passed: 38

Warning: 1583 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
