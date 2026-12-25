# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-25T08:45:11Z. Bankroll cash (research-selected trades): 308.34023255762156. Open positions: 26. Pools on watchlist: 35.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 36 | 28% | -19.1% | -39 to 1 | -692 |
| momentum, not picked | 6604 | 14% | -59.6% | -61 to -58 | -394193 |
| all momentum | 6640 | 14% | -59.4% | -61 to -58 | -394885 |
| control | 7337 | 7% | -18.8% | -20 to -18 | -138422 |
| dip buy | 68 | 26% | -12.6% | -26 to 1 | -863 |
| proven pools | 239 | 25% | -41.2% | -48 to -35 | -9878 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -59% (6619, 14%) | -19% (7337, 7%) | -13% (68, 26%) | -41% (239, 25%) |
| wide_sl50_tp100 | -59% (6619, 15%) | -19% (7337, 8%) | -11% (68, 31%) | -42% (239, 25%) |
| sl30_tp50 | -62% (6619, 16%) | -19% (7337, 8%) | -16% (68, 34%) | -42% (239, 26%) |
| sl50_tp50 | -62% (6619, 17%) | -19% (7337, 8%) | -15% (68, 38%) | -42% (239, 26%) |
| no_stop_tp100 | -59% (6619, 15%) | -19% (7337, 8%) | -12% (68, 31%) | -42% (239, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 191861. Outcomes:

- missed_window: 118595
- low_liquidity: 36586
- proven_liquidity_gone: 17108
- no_momentum: 7393
- research_failed: 6616
- simulated failed buy: 2537
- proven_low_volume: 2313
- proven_price_collapsed_or_parabolic: 254
- proven: 241
- proven_no_uptrend: 114
- dip: 68
- research_passed: 36

Warning: 1536 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
