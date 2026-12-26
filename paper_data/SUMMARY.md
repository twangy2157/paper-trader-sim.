# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-26T06:44:40Z. Bankroll cash (research-selected trades): 269.79987288382125. Open positions: 24. Pools on watchlist: 38.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 37 | 27% | -19.6% | -38 to -1 | -730 |
| momentum, not picked | 6731 | 14% | -59.2% | -61 to -58 | -399216 |
| all momentum | 6768 | 14% | -59.0% | -60 to -58 | -399946 |
| control | 7436 | 7% | -18.7% | -20 to -18 | -139781 |
| dip buy | 68 | 26% | -12.6% | -26 to 1 | -863 |
| proven pools | 247 | 25% | -41.8% | -48 to -35 | -10338 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -59% (6747, 14%) | -19% (7436, 7%) | -13% (68, 26%) | -42% (247, 25%) |
| wide_sl50_tp100 | -59% (6747, 15%) | -19% (7436, 8%) | -11% (68, 31%) | -42% (247, 26%) |
| sl30_tp50 | -62% (6747, 15%) | -19% (7436, 8%) | -16% (68, 34%) | -42% (247, 26%) |
| sl50_tp50 | -62% (6747, 17%) | -19% (7436, 8%) | -15% (68, 38%) | -42% (247, 27%) |
| no_stop_tp100 | -59% (6747, 15%) | -19% (7436, 8%) | -12% (68, 31%) | -43% (247, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 195343. Outcomes:

- missed_window: 120862
- low_liquidity: 37181
- proven_liquidity_gone: 17406
- no_momentum: 7487
- research_failed: 6745
- simulated failed buy: 2573
- proven_low_volume: 2361
- proven_price_collapsed_or_parabolic: 256
- proven: 250
- proven_no_uptrend: 117
- dip: 68
- research_passed: 37

Warning: 1557 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
