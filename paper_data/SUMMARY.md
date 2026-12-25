# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-25T05:43:36Z. Bankroll cash (research-selected trades): 308.34023255762156. Open positions: 8. Pools on watchlist: 45.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 36 | 28% | -19.1% | -39 to 1 | -692 |
| momentum, not picked | 6588 | 14% | -59.6% | -61 to -58 | -393158 |
| all momentum | 6624 | 14% | -59.4% | -61 to -58 | -393849 |
| control | 7327 | 7% | -18.8% | -20 to -18 | -138126 |
| dip buy | 68 | 26% | -12.6% | -26 to 1 | -863 |
| proven pools | 238 | 25% | -41.0% | -48 to -34 | -9779 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -59% (6603, 14%) | -19% (7327, 7%) | -13% (68, 26%) | -41% (238, 25%) |
| wide_sl50_tp100 | -59% (6603, 15%) | -19% (7327, 8%) | -11% (68, 31%) | -42% (238, 25%) |
| sl30_tp50 | -62% (6603, 16%) | -19% (7327, 8%) | -16% (68, 34%) | -41% (238, 26%) |
| sl50_tp50 | -62% (6603, 17%) | -19% (7327, 8%) | -15% (68, 38%) | -42% (238, 26%) |
| no_stop_tp100 | -59% (6603, 15%) | -19% (7327, 8%) | -12% (68, 31%) | -42% (238, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 191188. Outcomes:

- missed_window: 118111
- low_liquidity: 36497
- proven_liquidity_gone: 17062
- no_momentum: 7373
- research_failed: 6592
- simulated failed buy: 2532
- proven_low_volume: 2310
- proven_price_collapsed_or_parabolic: 253
- proven: 240
- proven_no_uptrend: 114
- dip: 68
- research_passed: 36

Warning: 1534 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
