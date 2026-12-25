# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-25T23:01:46Z. Bankroll cash (research-selected trades): 208.34023255762156. Open positions: 7. Pools on watchlist: 62.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 36 | 28% | -19.1% | -39 to 1 | -692 |
| momentum, not picked | 6672 | 14% | -59.5% | -61 to -58 | -397365 |
| all momentum | 6708 | 14% | -59.3% | -61 to -58 | -398057 |
| control | 7395 | 7% | -18.8% | -20 to -18 | -139389 |
| dip buy | 68 | 26% | -12.6% | -26 to 1 | -863 |
| proven pools | 245 | 25% | -41.3% | -48 to -35 | -10150 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -59% (6687, 14%) | -19% (7395, 7%) | -13% (68, 26%) | -41% (245, 25%) |
| wide_sl50_tp100 | -59% (6687, 15%) | -19% (7395, 8%) | -11% (68, 31%) | -42% (245, 26%) |
| sl30_tp50 | -62% (6687, 15%) | -19% (7395, 8%) | -16% (68, 34%) | -42% (245, 26%) |
| sl50_tp50 | -62% (6687, 17%) | -19% (7395, 8%) | -15% (68, 38%) | -42% (245, 27%) |
| no_stop_tp100 | -59% (6687, 15%) | -19% (7395, 8%) | -12% (68, 31%) | -42% (245, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 193774. Outcomes:

- missed_window: 119928
- low_liquidity: 36889
- proven_liquidity_gone: 17243
- no_momentum: 7441
- research_failed: 6676
- simulated failed buy: 2549
- proven_low_volume: 2330
- proven_price_collapsed_or_parabolic: 254
- proven: 245
- proven_no_uptrend: 114
- dip: 68
- research_passed: 37

Warning: 1547 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
