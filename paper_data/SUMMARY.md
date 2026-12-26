# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-26T00:16:00Z. Bankroll cash (research-selected trades): 269.79987288382125. Open positions: 23. Pools on watchlist: 49.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 37 | 27% | -19.6% | -38 to -1 | -730 |
| momentum, not picked | 6677 | 14% | -59.4% | -61 to -58 | -397184 |
| all momentum | 6714 | 14% | -59.2% | -61 to -58 | -397914 |
| control | 7398 | 7% | -18.8% | -20 to -18 | -139403 |
| dip buy | 68 | 26% | -12.6% | -26 to 1 | -863 |
| proven pools | 245 | 25% | -41.3% | -48 to -35 | -10150 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -59% (6693, 14%) | -19% (7398, 7%) | -13% (68, 26%) | -41% (245, 25%) |
| wide_sl50_tp100 | -59% (6693, 15%) | -19% (7398, 8%) | -11% (68, 31%) | -42% (245, 26%) |
| sl30_tp50 | -62% (6693, 15%) | -19% (7398, 8%) | -16% (68, 34%) | -42% (245, 26%) |
| sl50_tp50 | -62% (6693, 17%) | -19% (7398, 8%) | -15% (68, 38%) | -42% (245, 27%) |
| no_stop_tp100 | -59% (6693, 15%) | -19% (7398, 8%) | -12% (68, 31%) | -42% (245, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 194081. Outcomes:

- missed_window: 120100
- low_liquidity: 36962
- proven_liquidity_gone: 17273
- no_momentum: 7447
- research_failed: 6695
- simulated failed buy: 2551
- proven_low_volume: 2335
- proven_price_collapsed_or_parabolic: 254
- proven: 245
- proven_no_uptrend: 114
- dip: 68
- research_passed: 37

Warning: 1548 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
