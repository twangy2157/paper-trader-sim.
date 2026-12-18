# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-18T15:24:41Z. Bankroll cash (research-selected trades): 257.20648743230527. Open positions: 23. Pools on watchlist: 37.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 31 | 29% | -20.6% | -42 to 1 | -643 |
| momentum, not picked | 5752 | 14% | -60.8% | -62 to -59 | -350370 |
| all momentum | 5783 | 14% | -60.6% | -62 to -59 | -351013 |
| control | 6446 | 7% | -19.2% | -20 to -18 | -124207 |
| dip buy | 64 | 27% | -13.1% | -28 to 1 | -843 |
| proven pools | 201 | 24% | -41.4% | -49 to -34 | -8338 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -61% (5762, 14%) | -19% (6446, 7%) | -13% (64, 27%) | -41% (201, 24%) |
| wide_sl50_tp100 | -60% (5762, 15%) | -19% (6446, 7%) | -12% (64, 31%) | -42% (201, 24%) |
| sl30_tp50 | -63% (5762, 15%) | -19% (6446, 8%) | -16% (64, 34%) | -41% (201, 24%) |
| sl50_tp50 | -63% (5762, 17%) | -19% (6446, 8%) | -16% (64, 39%) | -42% (201, 25%) |
| no_stop_tp100 | -60% (5762, 15%) | -20% (6446, 7%) | -13% (64, 31%) | -42% (201, 25%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 166689. Outcomes:

- missed_window: 104334
- low_liquidity: 30845
- proven_liquidity_gone: 14306
- no_momentum: 6501
- research_failed: 5761
- simulated failed buy: 2241
- proven_low_volume: 2085
- proven_price_collapsed_or_parabolic: 222
- proven: 202
- proven_no_uptrend: 95
- dip: 65
- research_passed: 32

Warning: 1362 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
