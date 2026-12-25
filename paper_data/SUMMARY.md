# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-25T04:21:36Z. Bankroll cash (research-selected trades): 308.34023255762156. Open positions: 14. Pools on watchlist: 49.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 36 | 28% | -19.1% | -39 to 1 | -692 |
| momentum, not picked | 6586 | 14% | -59.6% | -61 to -58 | -393143 |
| all momentum | 6622 | 14% | -59.4% | -61 to -58 | -393835 |
| control | 7324 | 7% | -18.8% | -20 to -18 | -138191 |
| dip buy | 68 | 26% | -12.6% | -26 to 1 | -863 |
| proven pools | 236 | 25% | -40.5% | -48 to -34 | -9578 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -59% (6601, 14%) | -19% (7324, 7%) | -13% (68, 26%) | -40% (236, 25%) |
| wide_sl50_tp100 | -59% (6601, 15%) | -19% (7324, 8%) | -11% (68, 31%) | -41% (236, 25%) |
| sl30_tp50 | -62% (6601, 16%) | -19% (7324, 8%) | -16% (68, 34%) | -41% (236, 26%) |
| sl50_tp50 | -62% (6601, 17%) | -19% (7324, 8%) | -15% (68, 38%) | -41% (236, 27%) |
| no_stop_tp100 | -59% (6601, 15%) | -19% (7324, 8%) | -12% (68, 31%) | -42% (236, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 191130. Outcomes:

- missed_window: 118062
- low_liquidity: 36495
- proven_liquidity_gone: 17056
- no_momentum: 7373
- research_failed: 6592
- simulated failed buy: 2532
- proven_low_volume: 2310
- proven_price_collapsed_or_parabolic: 253
- proven: 239
- proven_no_uptrend: 114
- dip: 68
- research_passed: 36

Warning: 1534 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
