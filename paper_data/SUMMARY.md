# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-26T01:20:31Z. Bankroll cash (research-selected trades): 269.79987288382125. Open positions: 16. Pools on watchlist: 60.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 37 | 27% | -19.6% | -38 to -1 | -730 |
| momentum, not picked | 6695 | 14% | -59.4% | -61 to -58 | -398007 |
| all momentum | 6732 | 14% | -59.1% | -61 to -58 | -398737 |
| control | 7403 | 7% | -18.7% | -20 to -18 | -139383 |
| dip buy | 68 | 26% | -12.6% | -26 to 1 | -863 |
| proven pools | 245 | 25% | -41.3% | -48 to -35 | -10150 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -59% (6711, 14%) | -19% (7403, 7%) | -13% (68, 26%) | -41% (245, 25%) |
| wide_sl50_tp100 | -59% (6711, 15%) | -19% (7403, 8%) | -11% (68, 31%) | -42% (245, 26%) |
| sl30_tp50 | -62% (6711, 15%) | -19% (7403, 8%) | -16% (68, 34%) | -42% (245, 26%) |
| sl50_tp50 | -62% (6711, 17%) | -19% (7403, 8%) | -15% (68, 38%) | -42% (245, 27%) |
| no_stop_tp100 | -59% (6711, 15%) | -19% (7403, 8%) | -12% (68, 31%) | -42% (245, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 194331. Outcomes:

- missed_window: 120263
- low_liquidity: 37003
- proven_liquidity_gone: 17287
- no_momentum: 7452
- research_failed: 6705
- simulated failed buy: 2555
- proven_low_volume: 2346
- proven_price_collapsed_or_parabolic: 255
- proven: 246
- proven_no_uptrend: 114
- dip: 68
- research_passed: 37

Warning: 1549 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
