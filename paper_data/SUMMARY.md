# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-26T15:19:41Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 18. Pools on watchlist: 46.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 6806 | 14% | -58.9% | -60 to -57 | -401480 |
| all momentum | 6844 | 14% | -58.7% | -60 to -57 | -402248 |
| control | 7497 | 7% | -18.7% | -20 to -18 | -140692 |
| dip buy | 68 | 26% | -12.6% | -26 to 1 | -863 |
| proven pools | 256 | 25% | -41.4% | -48 to -35 | -10627 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -59% (6823, 14%) | -19% (7497, 7%) | -13% (68, 26%) | -41% (256, 25%) |
| wide_sl50_tp100 | -59% (6823, 15%) | -19% (7497, 8%) | -11% (68, 31%) | -42% (256, 26%) |
| sl30_tp50 | -62% (6823, 15%) | -19% (7497, 8%) | -16% (68, 34%) | -42% (256, 26%) |
| sl50_tp50 | -61% (6823, 17%) | -19% (7497, 8%) | -15% (68, 38%) | -42% (256, 27%) |
| no_stop_tp100 | -59% (6823, 15%) | -19% (7497, 8%) | -12% (68, 31%) | -42% (256, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 196902. Outcomes:

- missed_window: 121799
- low_liquidity: 37440
- proven_liquidity_gone: 17570
- no_momentum: 7546
- research_failed: 6818
- simulated failed buy: 2594
- proven_low_volume: 2392
- proven_price_collapsed_or_parabolic: 259
- proven: 257
- proven_no_uptrend: 121
- dip: 68
- research_passed: 38

Warning: 1567 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
