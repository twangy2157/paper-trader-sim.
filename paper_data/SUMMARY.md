# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-27T06:53:42Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 20. Pools on watchlist: 54.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 6925 | 13% | -58.3% | -60 to -57 | -404271 |
| all momentum | 6963 | 14% | -58.1% | -60 to -57 | -405039 |
| control | 7545 | 7% | -18.7% | -19 to -18 | -141669 |
| dip buy | 69 | 28% | -11.2% | -25 to 3 | -779 |
| proven pools | 263 | 25% | -42.4% | -49 to -36 | -11175 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -58% (6942, 14%) | -19% (7545, 7%) | -11% (69, 28%) | -42% (263, 25%) |
| wide_sl50_tp100 | -58% (6942, 15%) | -19% (7545, 8%) | -9% (69, 32%) | -43% (263, 25%) |
| sl30_tp50 | -61% (6942, 15%) | -19% (7545, 8%) | -15% (69, 35%) | -43% (263, 25%) |
| sl50_tp50 | -61% (6942, 17%) | -19% (7545, 8%) | -14% (69, 39%) | -43% (263, 26%) |
| no_stop_tp100 | -58% (6942, 15%) | -19% (7545, 8%) | -10% (69, 32%) | -43% (263, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 199502. Outcomes:

- missed_window: 123432
- low_liquidity: 37877
- proven_liquidity_gone: 17853
- no_momentum: 7595
- research_failed: 6937
- simulated failed buy: 2628
- proven_low_volume: 2422
- proven_price_collapsed_or_parabolic: 265
- proven: 264
- proven_no_uptrend: 121
- dip: 70
- research_passed: 38

Warning: 1572 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
