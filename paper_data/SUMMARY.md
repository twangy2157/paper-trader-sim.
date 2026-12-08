# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-08T20:17:54Z. Bankroll cash (research-selected trades): 311.72122454484645. Open positions: 11. Pools on watchlist: 37.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 30 | 27% | -22.8% | -44 to -1 | -688 |
| momentum, not picked | 4933 | 13% | -62.2% | -64 to -60 | -307471 |
| all momentum | 4963 | 13% | -62.0% | -64 to -60 | -308159 |
| control | 5721 | 7% | -19.4% | -20 to -19 | -111576 |
| dip buy | 55 | 27% | -14.7% | -30 to 2 | -812 |
| proven pools | 170 | 27% | -39.1% | -46 to -31 | -6663 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -62% (4942, 13%) | -19% (5721, 7%) | -15% (55, 27%) | -39% (170, 27%) |
| wide_sl50_tp100 | -62% (4942, 14%) | -20% (5721, 7%) | -15% (55, 31%) | -40% (170, 27%) |
| sl30_tp50 | -65% (4942, 15%) | -20% (5721, 7%) | -16% (55, 36%) | -39% (170, 28%) |
| sl50_tp50 | -64% (4942, 16%) | -20% (5721, 8%) | -18% (55, 40%) | -40% (170, 28%) |
| no_stop_tp100 | -62% (4942, 15%) | -20% (5721, 7%) | -16% (55, 31%) | -41% (170, 27%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 147855. Outcomes:

- missed_window: 93526
- low_liquidity: 26620
- proven_liquidity_gone: 12594
- no_momentum: 5770
- research_failed: 4939
- simulated failed buy: 1971
- proven_low_volume: 1896
- proven_price_collapsed_or_parabolic: 201
- proven: 170
- proven_no_uptrend: 83
- dip: 55
- research_passed: 30

Warning: 1214 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
