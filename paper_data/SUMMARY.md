# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-27T15:15:00Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 17. Pools on watchlist: 58.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 6981 | 14% | -58.0% | -59 to -56 | -405585 |
| all momentum | 7019 | 14% | -57.8% | -59 to -56 | -406353 |
| control | 7599 | 7% | -18.6% | -19 to -18 | -142208 |
| dip buy | 70 | 29% | -9.8% | -23 to 4 | -689 |
| proven pools | 268 | 25% | -42.4% | -49 to -36 | -11382 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -58% (6998, 14%) | -19% (7599, 7%) | -10% (70, 29%) | -42% (268, 25%) |
| wide_sl50_tp100 | -58% (6998, 15%) | -19% (7599, 8%) | -8% (70, 33%) | -43% (268, 25%) |
| sl30_tp50 | -61% (6998, 15%) | -19% (7599, 8%) | -14% (70, 36%) | -43% (268, 26%) |
| sl50_tp50 | -60% (6998, 17%) | -19% (7599, 9%) | -14% (70, 40%) | -43% (268, 26%) |
| no_stop_tp100 | -58% (6998, 15%) | -19% (7599, 8%) | -9% (70, 33%) | -43% (268, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 201008. Outcomes:

- missed_window: 124310
- low_liquidity: 38189
- proven_liquidity_gone: 18028
- no_momentum: 7650
- research_failed: 6991
- simulated failed buy: 2645
- proven_low_volume: 2430
- proven: 268
- proven_price_collapsed_or_parabolic: 267
- proven_no_uptrend: 122
- dip: 70
- research_passed: 38

Warning: 1583 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
