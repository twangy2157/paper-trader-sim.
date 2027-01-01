# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2027-01-01T23:09:39Z. Bankroll cash (research-selected trades): 132.0735663172266. Open positions: 13. Pools on watchlist: 100.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 7562 | 14% | -57.0% | -58 to -56 | -431778 |
| all momentum | 7600 | 14% | -56.8% | -58 to -55 | -432546 |
| control | 8170 | 7% | -18.7% | -19 to -18 | -153627 |
| dip buy | 77 | 26% | -12.3% | -26 to 1 | -956 |
| proven pools | 304 | 27% | -42.1% | -48 to -36 | -12810 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -57% (7579, 14%) | -19% (8170, 7%) | -12% (77, 26%) | -42% (304, 27%) |
| wide_sl50_tp100 | -57% (7579, 15%) | -19% (8170, 8%) | -10% (77, 31%) | -42% (304, 28%) |
| sl30_tp50 | -60% (7579, 16%) | -19% (8170, 8%) | -16% (77, 32%) | -43% (304, 28%) |
| sl50_tp50 | -60% (7579, 17%) | -19% (8170, 8%) | -15% (77, 38%) | -43% (304, 29%) |
| no_stop_tp100 | -57% (7579, 16%) | -19% (8170, 8%) | -10% (77, 31%) | -42% (304, 29%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 224020. Outcomes:

- missed_window: 138831
- low_liquidity: 43057
- proven_liquidity_gone: 20088
- no_momentum: 8222
- research_failed: 7566
- simulated failed buy: 2831
- proven_low_volume: 2580
- proven: 304
- proven_price_collapsed_or_parabolic: 298
- proven_no_uptrend: 127
- dip: 77
- research_passed: 39

Warning: 1698 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
