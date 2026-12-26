# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-26T09:05:51Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 25. Pools on watchlist: 34.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 6757 | 14% | -59.1% | -61 to -58 | -399765 |
| all momentum | 6795 | 14% | -58.9% | -60 to -57 | -400533 |
| control | 7460 | 7% | -18.7% | -19 to -18 | -140234 |
| dip buy | 68 | 26% | -12.6% | -26 to 1 | -863 |
| proven pools | 248 | 25% | -41.5% | -48 to -35 | -10317 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -59% (6774, 14%) | -19% (7460, 7%) | -13% (68, 26%) | -42% (248, 25%) |
| wide_sl50_tp100 | -59% (6774, 15%) | -19% (7460, 8%) | -11% (68, 31%) | -42% (248, 26%) |
| sl30_tp50 | -62% (6774, 15%) | -19% (7460, 8%) | -16% (68, 34%) | -42% (248, 26%) |
| sl50_tp50 | -61% (6774, 17%) | -19% (7460, 8%) | -15% (68, 38%) | -42% (248, 27%) |
| no_stop_tp100 | -59% (6774, 15%) | -19% (7460, 8%) | -12% (68, 31%) | -43% (248, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 195849. Outcomes:

- missed_window: 121163
- low_liquidity: 37260
- proven_liquidity_gone: 17461
- no_momentum: 7512
- research_failed: 6769
- simulated failed buy: 2580
- proven_low_volume: 2371
- proven_price_collapsed_or_parabolic: 256
- proven: 253
- proven_no_uptrend: 118
- dip: 68
- research_passed: 38

Warning: 1561 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
