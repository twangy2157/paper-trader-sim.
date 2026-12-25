# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-25T03:01:16Z. Bankroll cash (research-selected trades): 308.34023255762156. Open positions: 23. Pools on watchlist: 34.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 36 | 28% | -19.1% | -39 to 1 | -692 |
| momentum, not picked | 6571 | 14% | -59.7% | -61 to -58 | -392744 |
| all momentum | 6607 | 14% | -59.5% | -61 to -58 | -393435 |
| control | 7314 | 7% | -18.8% | -20 to -18 | -138086 |
| dip buy | 68 | 26% | -12.6% | -26 to 1 | -863 |
| proven pools | 236 | 25% | -40.5% | -48 to -34 | -9578 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -60% (6586, 14%) | -19% (7314, 7%) | -13% (68, 26%) | -40% (236, 25%) |
| wide_sl50_tp100 | -59% (6586, 15%) | -19% (7314, 8%) | -11% (68, 31%) | -41% (236, 25%) |
| sl30_tp50 | -62% (6586, 16%) | -19% (7314, 8%) | -16% (68, 34%) | -41% (236, 26%) |
| sl50_tp50 | -62% (6586, 17%) | -19% (7314, 8%) | -15% (68, 38%) | -41% (236, 27%) |
| no_stop_tp100 | -59% (6586, 15%) | -19% (7314, 8%) | -12% (68, 31%) | -42% (236, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 190837. Outcomes:

- missed_window: 117891
- low_liquidity: 36430
- proven_liquidity_gone: 17026
- no_momentum: 7366
- research_failed: 6584
- simulated failed buy: 2527
- proven_low_volume: 2306
- proven_price_collapsed_or_parabolic: 251
- proven: 238
- proven_no_uptrend: 114
- dip: 68
- research_passed: 36

Warning: 1530 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
