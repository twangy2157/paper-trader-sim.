# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-27T07:25:44Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 23. Pools on watchlist: 51.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 6931 | 13% | -58.3% | -60 to -57 | -404588 |
| all momentum | 6969 | 14% | -58.1% | -59 to -57 | -405356 |
| control | 7549 | 7% | -18.7% | -20 to -18 | -141645 |
| dip buy | 69 | 28% | -11.2% | -25 to 3 | -779 |
| proven pools | 263 | 25% | -42.4% | -49 to -36 | -11175 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -58% (6948, 14%) | -19% (7549, 7%) | -11% (69, 28%) | -42% (263, 25%) |
| wide_sl50_tp100 | -58% (6948, 15%) | -19% (7549, 8%) | -9% (69, 32%) | -43% (263, 25%) |
| sl30_tp50 | -61% (6948, 15%) | -19% (7549, 8%) | -15% (69, 35%) | -43% (263, 25%) |
| sl50_tp50 | -61% (6948, 17%) | -19% (7549, 8%) | -14% (69, 39%) | -43% (263, 26%) |
| no_stop_tp100 | -58% (6948, 15%) | -19% (7549, 8%) | -10% (69, 32%) | -43% (263, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 199621. Outcomes:

- missed_window: 123499
- low_liquidity: 37909
- proven_liquidity_gone: 17859
- no_momentum: 7604
- research_failed: 6941
- simulated failed buy: 2629
- proven_low_volume: 2422
- proven_price_collapsed_or_parabolic: 265
- proven: 264
- proven_no_uptrend: 121
- dip: 70
- research_passed: 38

Warning: 1572 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
