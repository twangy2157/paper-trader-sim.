# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2027-01-01T10:18:29Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 18. Pools on watchlist: 42.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 7520 | 14% | -57.1% | -58 to -56 | -430379 |
| all momentum | 7558 | 14% | -57.0% | -58 to -56 | -431147 |
| control | 8138 | 7% | -18.7% | -20 to -18 | -153211 |
| dip buy | 77 | 26% | -12.3% | -26 to 1 | -956 |
| proven pools | 300 | 27% | -41.7% | -48 to -35 | -12546 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -57% (7537, 14%) | -19% (8138, 7%) | -12% (77, 26%) | -42% (300, 27%) |
| wide_sl50_tp100 | -57% (7537, 15%) | -19% (8138, 8%) | -10% (77, 31%) | -42% (300, 28%) |
| sl30_tp50 | -60% (7537, 16%) | -19% (8138, 8%) | -16% (77, 32%) | -42% (300, 28%) |
| sl50_tp50 | -60% (7537, 17%) | -19% (8138, 8%) | -15% (77, 38%) | -42% (300, 29%) |
| no_stop_tp100 | -57% (7537, 15%) | -19% (8138, 8%) | -10% (77, 31%) | -42% (300, 29%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 222294. Outcomes:

- missed_window: 137659
- low_liquidity: 42702
- proven_liquidity_gone: 19984
- no_momentum: 8189
- research_failed: 7529
- simulated failed buy: 2818
- proven_low_volume: 2574
- proven: 302
- proven_price_collapsed_or_parabolic: 295
- proven_no_uptrend: 127
- dip: 77
- research_passed: 38

Warning: 1690 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
