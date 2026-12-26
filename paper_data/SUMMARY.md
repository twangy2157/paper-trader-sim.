# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-26T03:38:40Z. Bankroll cash (research-selected trades): 269.79987288382125. Open positions: 21. Pools on watchlist: 59.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 37 | 27% | -19.6% | -38 to -1 | -730 |
| momentum, not picked | 6715 | 13% | -59.3% | -61 to -58 | -398715 |
| all momentum | 6752 | 14% | -59.1% | -61 to -58 | -399446 |
| control | 7420 | 7% | -18.7% | -20 to -18 | -139562 |
| dip buy | 68 | 26% | -12.6% | -26 to 1 | -863 |
| proven pools | 245 | 25% | -41.3% | -48 to -35 | -10150 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -59% (6731, 14%) | -19% (7420, 7%) | -13% (68, 26%) | -41% (245, 25%) |
| wide_sl50_tp100 | -59% (6731, 15%) | -19% (7420, 8%) | -11% (68, 31%) | -42% (245, 26%) |
| sl30_tp50 | -62% (6731, 15%) | -19% (7420, 8%) | -16% (68, 34%) | -42% (245, 26%) |
| sl50_tp50 | -62% (6731, 17%) | -19% (7420, 8%) | -15% (68, 38%) | -42% (245, 27%) |
| no_stop_tp100 | -59% (6731, 15%) | -19% (7420, 8%) | -12% (68, 31%) | -42% (245, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 194861. Outcomes:

- missed_window: 120571
- low_liquidity: 37104
- proven_liquidity_gone: 17346
- no_momentum: 7473
- research_failed: 6725
- simulated failed buy: 2566
- proven_low_volume: 2353
- proven_price_collapsed_or_parabolic: 255
- proven: 247
- proven_no_uptrend: 116
- dip: 68
- research_passed: 37

Warning: 1554 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
