# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-26T03:59:40Z. Bankroll cash (research-selected trades): 269.79987288382125. Open positions: 16. Pools on watchlist: 37.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 37 | 27% | -19.6% | -38 to -1 | -730 |
| momentum, not picked | 6720 | 13% | -59.3% | -61 to -58 | -398833 |
| all momentum | 6757 | 14% | -59.0% | -60 to -58 | -399563 |
| control | 7424 | 7% | -18.7% | -20 to -18 | -139720 |
| dip buy | 68 | 26% | -12.6% | -26 to 1 | -863 |
| proven pools | 246 | 25% | -41.6% | -48 to -35 | -10250 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -59% (6736, 14%) | -19% (7424, 7%) | -13% (68, 26%) | -42% (246, 25%) |
| wide_sl50_tp100 | -59% (6736, 15%) | -19% (7424, 8%) | -11% (68, 31%) | -42% (246, 26%) |
| sl30_tp50 | -62% (6736, 15%) | -19% (7424, 8%) | -16% (68, 34%) | -42% (246, 26%) |
| sl50_tp50 | -62% (6736, 17%) | -19% (7424, 8%) | -15% (68, 38%) | -42% (246, 27%) |
| no_stop_tp100 | -59% (6736, 15%) | -19% (7424, 8%) | -12% (68, 31%) | -43% (246, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 194952. Outcomes:

- missed_window: 120636
- low_liquidity: 37112
- proven_liquidity_gone: 17357
- no_momentum: 7475
- research_failed: 6727
- simulated failed buy: 2568
- proven_low_volume: 2353
- proven_price_collapsed_or_parabolic: 255
- proven: 248
- proven_no_uptrend: 116
- dip: 68
- research_passed: 37

Warning: 1555 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
