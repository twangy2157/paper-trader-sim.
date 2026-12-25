# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-25T16:43:38Z. Bankroll cash (research-selected trades): 308.34023255762156. Open positions: 17. Pools on watchlist: 36.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 36 | 28% | -19.1% | -39 to 1 | -692 |
| momentum, not picked | 6640 | 14% | -59.6% | -61 to -58 | -396065 |
| all momentum | 6676 | 14% | -59.3% | -61 to -58 | -396756 |
| control | 7373 | 7% | -18.8% | -20 to -18 | -139070 |
| dip buy | 68 | 26% | -12.6% | -26 to 1 | -863 |
| proven pools | 241 | 25% | -41.3% | -48 to -35 | -9975 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -59% (6655, 14%) | -19% (7373, 7%) | -13% (68, 26%) | -41% (241, 25%) |
| wide_sl50_tp100 | -59% (6655, 15%) | -19% (7373, 8%) | -11% (68, 31%) | -42% (241, 25%) |
| sl30_tp50 | -62% (6655, 15%) | -19% (7373, 8%) | -16% (68, 34%) | -42% (241, 26%) |
| sl50_tp50 | -62% (6655, 17%) | -19% (7373, 8%) | -15% (68, 38%) | -42% (241, 27%) |
| no_stop_tp100 | -59% (6655, 15%) | -19% (7373, 8%) | -12% (68, 31%) | -42% (241, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 193167. Outcomes:

- missed_window: 119584
- low_liquidity: 36761
- proven_liquidity_gone: 17168
- no_momentum: 7422
- research_failed: 6649
- simulated failed buy: 2546
- proven_low_volume: 2321
- proven_price_collapsed_or_parabolic: 254
- proven: 244
- proven_no_uptrend: 114
- dip: 68
- research_passed: 36

Warning: 1544 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
