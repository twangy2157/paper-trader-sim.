# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-25T16:00:00Z. Bankroll cash (research-selected trades): 308.34023255762156. Open positions: 13. Pools on watchlist: 36.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 36 | 28% | -19.1% | -39 to 1 | -692 |
| momentum, not picked | 6635 | 14% | -59.6% | -61 to -58 | -395850 |
| all momentum | 6671 | 14% | -59.4% | -61 to -58 | -396541 |
| control | 7369 | 7% | -18.8% | -20 to -18 | -139053 |
| dip buy | 68 | 26% | -12.6% | -26 to 1 | -863 |
| proven pools | 241 | 25% | -41.3% | -48 to -35 | -9975 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -59% (6650, 14%) | -19% (7369, 7%) | -13% (68, 26%) | -41% (241, 25%) |
| wide_sl50_tp100 | -59% (6650, 15%) | -19% (7369, 8%) | -11% (68, 31%) | -42% (241, 25%) |
| sl30_tp50 | -62% (6650, 15%) | -19% (7369, 8%) | -16% (68, 34%) | -42% (241, 26%) |
| sl50_tp50 | -62% (6650, 17%) | -19% (7369, 8%) | -15% (68, 38%) | -42% (241, 27%) |
| no_stop_tp100 | -59% (6650, 15%) | -19% (7369, 8%) | -12% (68, 31%) | -42% (241, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 193010. Outcomes:

- missed_window: 119506
- low_liquidity: 36724
- proven_liquidity_gone: 17145
- no_momentum: 7417
- research_failed: 6643
- simulated failed buy: 2543
- proven_low_volume: 2318
- proven_price_collapsed_or_parabolic: 254
- proven: 242
- proven_no_uptrend: 114
- dip: 68
- research_passed: 36

Warning: 1543 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
