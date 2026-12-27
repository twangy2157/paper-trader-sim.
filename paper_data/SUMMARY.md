# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-27T06:32:36Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 16. Pools on watchlist: 54.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 6924 | 13% | -58.3% | -60 to -57 | -404264 |
| all momentum | 6962 | 14% | -58.1% | -60 to -57 | -405032 |
| control | 7544 | 7% | -18.7% | -20 to -18 | -141694 |
| dip buy | 69 | 28% | -11.2% | -25 to 3 | -779 |
| proven pools | 263 | 25% | -42.4% | -49 to -36 | -11175 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -58% (6941, 14%) | -19% (7544, 7%) | -11% (69, 28%) | -42% (263, 25%) |
| wide_sl50_tp100 | -58% (6941, 15%) | -19% (7544, 8%) | -9% (69, 32%) | -43% (263, 25%) |
| sl30_tp50 | -61% (6941, 15%) | -19% (7544, 8%) | -15% (69, 35%) | -43% (263, 25%) |
| sl50_tp50 | -61% (6941, 17%) | -19% (7544, 8%) | -14% (69, 39%) | -43% (263, 26%) |
| no_stop_tp100 | -58% (6941, 15%) | -19% (7544, 8%) | -10% (69, 32%) | -43% (263, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 199407. Outcomes:

- missed_window: 123375
- low_liquidity: 37855
- proven_liquidity_gone: 17847
- no_momentum: 7593
- research_failed: 6933
- simulated failed buy: 2627
- proven_low_volume: 2419
- proven_price_collapsed_or_parabolic: 265
- proven: 264
- proven_no_uptrend: 121
- dip: 70
- research_passed: 38

Warning: 1572 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
