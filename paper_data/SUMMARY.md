# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-25T19:06:37Z. Bankroll cash (research-selected trades): 208.34023255762156. Open positions: 20. Pools on watchlist: 39.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 36 | 28% | -19.1% | -39 to 1 | -692 |
| momentum, not picked | 6666 | 14% | -59.5% | -61 to -58 | -397233 |
| all momentum | 6702 | 14% | -59.3% | -61 to -58 | -397925 |
| control | 7389 | 7% | -18.8% | -20 to -18 | -139356 |
| dip buy | 68 | 26% | -12.6% | -26 to 1 | -863 |
| proven pools | 242 | 25% | -41.0% | -48 to -34 | -9951 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -59% (6681, 14%) | -19% (7389, 7%) | -13% (68, 26%) | -41% (242, 25%) |
| wide_sl50_tp100 | -59% (6681, 15%) | -19% (7389, 8%) | -11% (68, 31%) | -42% (242, 26%) |
| sl30_tp50 | -62% (6681, 15%) | -19% (7389, 8%) | -16% (68, 34%) | -41% (242, 26%) |
| sl50_tp50 | -62% (6681, 17%) | -19% (7389, 8%) | -15% (68, 38%) | -42% (242, 27%) |
| no_stop_tp100 | -59% (6681, 15%) | -19% (7389, 8%) | -12% (68, 31%) | -42% (242, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 193699. Outcomes:

- missed_window: 119878
- low_liquidity: 36881
- proven_liquidity_gone: 17231
- no_momentum: 7441
- research_failed: 6674
- simulated failed buy: 2548
- proven_low_volume: 2328
- proven_price_collapsed_or_parabolic: 254
- proven: 245
- proven_no_uptrend: 114
- dip: 68
- research_passed: 37

Warning: 1546 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
