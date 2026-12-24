# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-24T17:40:30Z. Bankroll cash (research-selected trades): 308.34023255762156. Open positions: 14. Pools on watchlist: 66.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 36 | 28% | -19.1% | -39 to 1 | -692 |
| momentum, not picked | 6516 | 14% | -59.7% | -61 to -58 | -389627 |
| all momentum | 6552 | 14% | -59.5% | -61 to -58 | -390319 |
| control | 7284 | 7% | -18.8% | -20 to -18 | -137282 |
| dip buy | 68 | 26% | -12.6% | -26 to 1 | -863 |
| proven pools | 234 | 25% | -41.1% | -48 to -35 | -9644 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6531, 14%) | -19% (7284, 7%) | -13% (68, 26%) | -41% (234, 25%) |
| wide_sl50_tp100 | -59% (6531, 15%) | -19% (7284, 8%) | -11% (68, 31%) | -42% (234, 25%) |
| sl30_tp50 | -62% (6531, 16%) | -19% (7284, 8%) | -16% (68, 34%) | -41% (234, 26%) |
| sl50_tp50 | -62% (6531, 17%) | -19% (7284, 8%) | -15% (68, 38%) | -42% (234, 26%) |
| no_stop_tp100 | -59% (6531, 15%) | -19% (7284, 8%) | -12% (68, 31%) | -42% (234, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 189407. Outcomes:

- missed_window: 117065
- low_liquidity: 36113
- proven_liquidity_gone: 16866
- no_momentum: 7335
- research_failed: 6522
- simulated failed buy: 2512
- proven_low_volume: 2295
- proven_price_collapsed_or_parabolic: 248
- proven: 235
- proven_no_uptrend: 112
- dip: 68
- research_passed: 36

Warning: 1521 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
