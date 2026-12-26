# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-26T07:49:40Z. Bankroll cash (research-selected trades): 169.79987288382125. Open positions: 26. Pools on watchlist: 48.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 37 | 27% | -19.6% | -38 to -1 | -730 |
| momentum, not picked | 6746 | 14% | -59.1% | -61 to -58 | -399331 |
| all momentum | 6783 | 14% | -58.9% | -60 to -57 | -400062 |
| control | 7443 | 7% | -18.7% | -20 to -18 | -140011 |
| dip buy | 68 | 26% | -12.6% | -26 to 1 | -863 |
| proven pools | 248 | 25% | -41.5% | -48 to -35 | -10317 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -59% (6762, 14%) | -19% (7443, 7%) | -13% (68, 26%) | -42% (248, 25%) |
| wide_sl50_tp100 | -59% (6762, 15%) | -19% (7443, 8%) | -11% (68, 31%) | -42% (248, 26%) |
| sl30_tp50 | -62% (6762, 15%) | -19% (7443, 8%) | -16% (68, 34%) | -42% (248, 26%) |
| sl50_tp50 | -61% (6762, 17%) | -19% (7443, 8%) | -15% (68, 38%) | -42% (248, 27%) |
| no_stop_tp100 | -59% (6762, 15%) | -19% (7443, 8%) | -12% (68, 31%) | -43% (248, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 195574. Outcomes:

- missed_window: 120998
- low_liquidity: 37225
- proven_liquidity_gone: 17424
- no_momentum: 7500
- research_failed: 6756
- simulated failed buy: 2575
- proven_low_volume: 2367
- proven_price_collapsed_or_parabolic: 256
- proven: 250
- proven_no_uptrend: 117
- dip: 68
- research_passed: 38

Warning: 1558 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
