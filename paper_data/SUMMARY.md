# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-25T23:44:25Z. Bankroll cash (research-selected trades): 269.79987288382125. Open positions: 19. Pools on watchlist: 45.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 37 | 27% | -19.6% | -38 to -1 | -730 |
| momentum, not picked | 6674 | 14% | -59.5% | -61 to -58 | -397366 |
| all momentum | 6711 | 14% | -59.2% | -61 to -58 | -398096 |
| control | 7397 | 7% | -18.8% | -20 to -18 | -139396 |
| dip buy | 68 | 26% | -12.6% | -26 to 1 | -863 |
| proven pools | 245 | 25% | -41.3% | -48 to -35 | -10150 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -59% (6690, 14%) | -19% (7397, 7%) | -13% (68, 26%) | -41% (245, 25%) |
| wide_sl50_tp100 | -59% (6690, 15%) | -19% (7397, 8%) | -11% (68, 31%) | -42% (245, 26%) |
| sl30_tp50 | -62% (6690, 15%) | -19% (7397, 8%) | -16% (68, 34%) | -42% (245, 26%) |
| sl50_tp50 | -62% (6690, 17%) | -19% (7397, 8%) | -15% (68, 38%) | -42% (245, 27%) |
| no_stop_tp100 | -59% (6690, 15%) | -19% (7397, 8%) | -12% (68, 31%) | -42% (245, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 193958. Outcomes:

- missed_window: 120035
- low_liquidity: 36920
- proven_liquidity_gone: 17267
- no_momentum: 7446
- research_failed: 6688
- simulated failed buy: 2550
- proven_low_volume: 2334
- proven_price_collapsed_or_parabolic: 254
- proven: 245
- proven_no_uptrend: 114
- dip: 68
- research_passed: 37

Warning: 1547 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
