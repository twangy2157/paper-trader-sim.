# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-27T17:11:41Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 21. Pools on watchlist: 42.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 6999 | 14% | -57.9% | -59 to -56 | -406147 |
| all momentum | 7037 | 14% | -57.7% | -59 to -56 | -406915 |
| control | 7616 | 7% | -18.6% | -19 to -18 | -142402 |
| dip buy | 70 | 29% | -9.8% | -23 to 4 | -689 |
| proven pools | 268 | 25% | -42.4% | -49 to -36 | -11382 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -58% (7016, 14%) | -19% (7616, 7%) | -10% (70, 29%) | -42% (268, 25%) |
| wide_sl50_tp100 | -58% (7016, 15%) | -19% (7616, 8%) | -8% (70, 33%) | -43% (268, 25%) |
| sl30_tp50 | -61% (7016, 15%) | -19% (7616, 8%) | -14% (70, 36%) | -43% (268, 26%) |
| sl50_tp50 | -60% (7016, 17%) | -19% (7616, 9%) | -14% (70, 40%) | -43% (268, 26%) |
| no_stop_tp100 | -58% (7016, 15%) | -19% (7616, 8%) | -9% (70, 33%) | -43% (268, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 201519. Outcomes:

- missed_window: 124625
- low_liquidity: 38289
- proven_liquidity_gone: 18080
- no_momentum: 7672
- research_failed: 7006
- simulated failed buy: 2648
- proven_low_volume: 2432
- proven: 269
- proven_price_collapsed_or_parabolic: 267
- proven_no_uptrend: 122
- dip: 71
- research_passed: 38

Warning: 1584 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
