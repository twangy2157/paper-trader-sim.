# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-27T17:43:41Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 22. Pools on watchlist: 61.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 7001 | 14% | -58.0% | -59 to -56 | -406347 |
| all momentum | 7039 | 14% | -57.7% | -59 to -56 | -407115 |
| control | 7620 | 7% | -18.6% | -19 to -18 | -142518 |
| dip buy | 71 | 28% | -10.2% | -25 to 4 | -727 |
| proven pools | 268 | 25% | -42.4% | -49 to -36 | -11382 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -58% (7018, 14%) | -19% (7620, 7%) | -10% (71, 28%) | -42% (268, 25%) |
| wide_sl50_tp100 | -58% (7018, 15%) | -19% (7620, 8%) | -8% (71, 32%) | -43% (268, 25%) |
| sl30_tp50 | -61% (7018, 15%) | -19% (7620, 8%) | -15% (71, 35%) | -43% (268, 26%) |
| sl50_tp50 | -60% (7018, 17%) | -19% (7620, 9%) | -14% (71, 39%) | -43% (268, 26%) |
| no_stop_tp100 | -58% (7018, 15%) | -19% (7620, 8%) | -9% (71, 32%) | -43% (268, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 201652. Outcomes:

- missed_window: 124696
- low_liquidity: 38322
- proven_liquidity_gone: 18096
- no_momentum: 7675
- research_failed: 7010
- simulated failed buy: 2649
- proven_low_volume: 2435
- proven: 270
- proven_price_collapsed_or_parabolic: 268
- proven_no_uptrend: 122
- dip: 71
- research_passed: 38

Warning: 1586 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
