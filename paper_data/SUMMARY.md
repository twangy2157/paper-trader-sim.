# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-26T15:52:47Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 17. Pools on watchlist: 64.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 6814 | 14% | -58.9% | -60 to -57 | -401768 |
| all momentum | 6852 | 14% | -58.7% | -60 to -57 | -402535 |
| control | 7501 | 7% | -18.7% | -20 to -18 | -140905 |
| dip buy | 68 | 26% | -12.6% | -26 to 1 | -863 |
| proven pools | 256 | 25% | -41.4% | -48 to -35 | -10627 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -59% (6831, 14%) | -19% (7501, 7%) | -13% (68, 26%) | -41% (256, 25%) |
| wide_sl50_tp100 | -59% (6831, 15%) | -19% (7501, 8%) | -11% (68, 31%) | -42% (256, 26%) |
| sl30_tp50 | -61% (6831, 15%) | -19% (7501, 8%) | -16% (68, 34%) | -42% (256, 26%) |
| sl50_tp50 | -61% (6831, 17%) | -19% (7501, 8%) | -15% (68, 38%) | -42% (256, 27%) |
| no_stop_tp100 | -59% (6831, 15%) | -19% (7501, 8%) | -12% (68, 31%) | -42% (256, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 197031. Outcomes:

- missed_window: 121879
- low_liquidity: 37461
- proven_liquidity_gone: 17586
- no_momentum: 7549
- research_failed: 6825
- simulated failed buy: 2594
- proven_low_volume: 2393
- proven_price_collapsed_or_parabolic: 259
- proven: 258
- proven_no_uptrend: 121
- dip: 68
- research_passed: 38

Warning: 1567 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
