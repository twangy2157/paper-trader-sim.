# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-26T05:39:34Z. Bankroll cash (research-selected trades): 269.79987288382125. Open positions: 11. Pools on watchlist: 35.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 37 | 27% | -19.6% | -38 to -1 | -730 |
| momentum, not picked | 6726 | 13% | -59.2% | -61 to -58 | -399002 |
| all momentum | 6763 | 14% | -59.0% | -60 to -57 | -399733 |
| control | 7430 | 7% | -18.7% | -20 to -18 | -139753 |
| dip buy | 68 | 26% | -12.6% | -26 to 1 | -863 |
| proven pools | 247 | 25% | -41.8% | -48 to -35 | -10338 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -59% (6742, 14%) | -19% (7430, 7%) | -13% (68, 26%) | -42% (247, 25%) |
| wide_sl50_tp100 | -59% (6742, 15%) | -19% (7430, 8%) | -11% (68, 31%) | -42% (247, 26%) |
| sl30_tp50 | -62% (6742, 15%) | -19% (7430, 8%) | -16% (68, 34%) | -42% (247, 26%) |
| sl50_tp50 | -62% (6742, 17%) | -19% (7430, 8%) | -15% (68, 38%) | -42% (247, 27%) |
| no_stop_tp100 | -59% (6742, 15%) | -19% (7430, 8%) | -12% (68, 31%) | -43% (247, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 195112. Outcomes:

- missed_window: 120747
- low_liquidity: 37131
- proven_liquidity_gone: 17374
- no_momentum: 7480
- research_failed: 6730
- simulated failed buy: 2571
- proven_low_volume: 2354
- proven_price_collapsed_or_parabolic: 256
- proven: 248
- proven_no_uptrend: 116
- dip: 68
- research_passed: 37

Warning: 1557 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
