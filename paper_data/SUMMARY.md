# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-25T00:07:42Z. Bankroll cash (research-selected trades): 308.34023255762156. Open positions: 17. Pools on watchlist: 40.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 36 | 28% | -19.1% | -39 to 1 | -692 |
| momentum, not picked | 6536 | 14% | -59.7% | -61 to -58 | -390567 |
| all momentum | 6572 | 14% | -59.4% | -61 to -58 | -391259 |
| control | 7300 | 7% | -18.7% | -20 to -18 | -137392 |
| dip buy | 68 | 26% | -12.6% | -26 to 1 | -863 |
| proven pools | 236 | 25% | -40.5% | -48 to -34 | -9578 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6551, 14%) | -19% (7300, 7%) | -13% (68, 26%) | -40% (236, 25%) |
| wide_sl50_tp100 | -59% (6551, 15%) | -19% (7300, 8%) | -11% (68, 31%) | -41% (236, 25%) |
| sl30_tp50 | -62% (6551, 16%) | -19% (7300, 8%) | -16% (68, 34%) | -41% (236, 26%) |
| sl50_tp50 | -62% (6551, 17%) | -19% (7300, 8%) | -15% (68, 38%) | -41% (236, 27%) |
| no_stop_tp100 | -59% (6551, 15%) | -19% (7300, 8%) | -12% (68, 31%) | -42% (236, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 190307. Outcomes:

- missed_window: 117619
- low_liquidity: 36298
- proven_liquidity_gone: 16968
- no_momentum: 7350
- research_failed: 6547
- simulated failed buy: 2520
- proven_low_volume: 2303
- proven_price_collapsed_or_parabolic: 250
- proven: 236
- proven_no_uptrend: 112
- dip: 68
- research_passed: 36

Warning: 1527 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
