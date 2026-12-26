# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-26T16:58:41Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 27. Pools on watchlist: 72.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 6826 | 14% | -58.8% | -60 to -57 | -402091 |
| all momentum | 6864 | 14% | -58.6% | -60 to -57 | -402859 |
| control | 7505 | 7% | -18.7% | -19 to -18 | -140940 |
| dip buy | 68 | 26% | -12.6% | -26 to 1 | -863 |
| proven pools | 256 | 25% | -41.4% | -48 to -35 | -10627 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -59% (6843, 14%) | -19% (7505, 7%) | -13% (68, 26%) | -41% (256, 25%) |
| wide_sl50_tp100 | -58% (6843, 15%) | -19% (7505, 8%) | -11% (68, 31%) | -42% (256, 26%) |
| sl30_tp50 | -61% (6843, 15%) | -19% (7505, 8%) | -16% (68, 34%) | -42% (256, 26%) |
| sl50_tp50 | -61% (6843, 17%) | -19% (7505, 8%) | -15% (68, 38%) | -42% (256, 27%) |
| no_stop_tp100 | -58% (6843, 15%) | -19% (7505, 8%) | -12% (68, 31%) | -42% (256, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 197351. Outcomes:

- missed_window: 122094
- low_liquidity: 37510
- proven_liquidity_gone: 17609
- no_momentum: 7557
- research_failed: 6843
- simulated failed buy: 2598
- proven_low_volume: 2395
- proven_price_collapsed_or_parabolic: 260
- proven: 258
- proven_no_uptrend: 121
- dip: 68
- research_passed: 38

Warning: 1568 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
