# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-26T13:18:15Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 7. Pools on watchlist: 58.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 6791 | 14% | -58.9% | -60 to -57 | -400762 |
| all momentum | 6829 | 14% | -58.7% | -60 to -57 | -401530 |
| control | 7484 | 7% | -18.7% | -20 to -18 | -140629 |
| dip buy | 68 | 26% | -12.6% | -26 to 1 | -863 |
| proven pools | 253 | 25% | -41.6% | -49 to -35 | -10543 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -59% (6808, 14%) | -19% (7484, 7%) | -13% (68, 26%) | -42% (253, 25%) |
| wide_sl50_tp100 | -59% (6808, 15%) | -19% (7484, 8%) | -11% (68, 31%) | -42% (253, 26%) |
| sl30_tp50 | -62% (6808, 15%) | -19% (7484, 8%) | -16% (68, 34%) | -42% (253, 26%) |
| sl50_tp50 | -61% (6808, 17%) | -19% (7484, 8%) | -15% (68, 38%) | -42% (253, 27%) |
| no_stop_tp100 | -59% (6808, 15%) | -19% (7484, 8%) | -12% (68, 31%) | -43% (253, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 196425. Outcomes:

- missed_window: 121521
- low_liquidity: 37348
- proven_liquidity_gone: 17520
- no_momentum: 7531
- research_failed: 6792
- simulated failed buy: 2587
- proven_low_volume: 2385
- proven_price_collapsed_or_parabolic: 259
- proven: 256
- proven_no_uptrend: 120
- dip: 68
- research_passed: 38

Warning: 1566 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
