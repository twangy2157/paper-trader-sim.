# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-25T18:22:48Z. Bankroll cash (research-selected trades): 308.34023255762156. Open positions: 21. Pools on watchlist: 42.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 36 | 28% | -19.1% | -39 to 1 | -692 |
| momentum, not picked | 6659 | 14% | -59.5% | -61 to -58 | -397099 |
| all momentum | 6695 | 14% | -59.3% | -61 to -58 | -397790 |
| control | 7384 | 7% | -18.8% | -20 to -18 | -139322 |
| dip buy | 68 | 26% | -12.6% | -26 to 1 | -863 |
| proven pools | 241 | 25% | -41.3% | -48 to -35 | -9975 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -59% (6674, 14%) | -19% (7384, 7%) | -13% (68, 26%) | -41% (241, 25%) |
| wide_sl50_tp100 | -59% (6674, 15%) | -19% (7384, 8%) | -11% (68, 31%) | -42% (241, 25%) |
| sl30_tp50 | -62% (6674, 15%) | -19% (7384, 8%) | -16% (68, 34%) | -42% (241, 26%) |
| sl50_tp50 | -62% (6674, 17%) | -19% (7384, 8%) | -15% (68, 38%) | -42% (241, 27%) |
| no_stop_tp100 | -59% (6674, 15%) | -19% (7384, 8%) | -12% (68, 31%) | -42% (241, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 193533. Outcomes:

- missed_window: 119788
- low_liquidity: 36844
- proven_liquidity_gone: 17205
- no_momentum: 7434
- research_failed: 6670
- simulated failed buy: 2548
- proven_low_volume: 2327
- proven_price_collapsed_or_parabolic: 254
- proven: 245
- proven_no_uptrend: 114
- dip: 68
- research_passed: 36

Warning: 1546 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
