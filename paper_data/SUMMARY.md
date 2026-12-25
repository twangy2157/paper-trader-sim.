# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-25T03:55:09Z. Bankroll cash (research-selected trades): 308.34023255762156. Open positions: 14. Pools on watchlist: 39.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 36 | 28% | -19.1% | -39 to 1 | -692 |
| momentum, not picked | 6584 | 14% | -59.6% | -61 to -58 | -393137 |
| all momentum | 6620 | 14% | -59.4% | -61 to -58 | -393828 |
| control | 7320 | 7% | -18.8% | -20 to -18 | -138067 |
| dip buy | 68 | 26% | -12.6% | -26 to 1 | -863 |
| proven pools | 236 | 25% | -40.5% | -48 to -34 | -9578 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -59% (6599, 14%) | -19% (7320, 7%) | -13% (68, 26%) | -40% (236, 25%) |
| wide_sl50_tp100 | -59% (6599, 15%) | -19% (7320, 8%) | -11% (68, 31%) | -41% (236, 25%) |
| sl30_tp50 | -62% (6599, 16%) | -19% (7320, 8%) | -16% (68, 34%) | -41% (236, 26%) |
| sl50_tp50 | -62% (6599, 17%) | -19% (7320, 8%) | -15% (68, 38%) | -41% (236, 27%) |
| no_stop_tp100 | -59% (6599, 15%) | -19% (7320, 8%) | -12% (68, 31%) | -42% (236, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 191036. Outcomes:

- missed_window: 118014
- low_liquidity: 36468
- proven_liquidity_gone: 17046
- no_momentum: 7371
- research_failed: 6588
- simulated failed buy: 2532
- proven_low_volume: 2308
- proven_price_collapsed_or_parabolic: 252
- proven: 239
- proven_no_uptrend: 114
- dip: 68
- research_passed: 36

Warning: 1534 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
