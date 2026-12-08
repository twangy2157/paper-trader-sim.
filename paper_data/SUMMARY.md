# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-08T19:35:32Z. Bankroll cash (research-selected trades): 311.72122454484645. Open positions: 29. Pools on watchlist: 35.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 30 | 27% | -22.8% | -44 to -1 | -688 |
| momentum, not picked | 4921 | 13% | -62.3% | -64 to -61 | -307262 |
| all momentum | 4951 | 13% | -62.1% | -64 to -60 | -307950 |
| control | 5708 | 6% | -19.4% | -20 to -18 | -111410 |
| dip buy | 55 | 27% | -14.7% | -30 to 2 | -812 |
| proven pools | 170 | 27% | -39.1% | -46 to -31 | -6663 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -62% (4930, 13%) | -19% (5708, 6%) | -15% (55, 27%) | -39% (170, 27%) |
| wide_sl50_tp100 | -62% (4930, 14%) | -20% (5708, 7%) | -15% (55, 31%) | -40% (170, 27%) |
| sl30_tp50 | -65% (4930, 15%) | -20% (5708, 7%) | -16% (55, 36%) | -39% (170, 28%) |
| sl50_tp50 | -64% (4930, 16%) | -20% (5708, 8%) | -18% (55, 40%) | -40% (170, 28%) |
| no_stop_tp100 | -62% (4930, 15%) | -20% (5708, 7%) | -16% (55, 31%) | -41% (170, 27%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 147738. Outcomes:

- missed_window: 93457
- low_liquidity: 26593
- proven_liquidity_gone: 12585
- no_momentum: 5768
- research_failed: 4934
- simulated failed buy: 1970
- proven_low_volume: 1893
- proven_price_collapsed_or_parabolic: 201
- proven: 170
- proven_no_uptrend: 82
- dip: 55
- research_passed: 30

Warning: 1213 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
