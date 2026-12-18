# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-18T03:04:11Z. Bankroll cash (research-selected trades): 357.20648743230527. Open positions: 4. Pools on watchlist: 49.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 31 | 29% | -20.6% | -42 to 1 | -643 |
| momentum, not picked | 5685 | 14% | -60.8% | -62 to -59 | -346200 |
| all momentum | 5716 | 14% | -60.6% | -62 to -59 | -346843 |
| control | 6363 | 7% | -19.2% | -20 to -18 | -122565 |
| dip buy | 63 | 27% | -12.6% | -27 to 2 | -799 |
| proven pools | 198 | 24% | -40.9% | -48 to -33 | -8106 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -61% (5695, 14%) | -19% (6363, 7%) | -13% (63, 27%) | -41% (198, 24%) |
| wide_sl50_tp100 | -61% (5695, 15%) | -19% (6363, 7%) | -11% (63, 32%) | -41% (198, 25%) |
| sl30_tp50 | -63% (5695, 15%) | -19% (6363, 8%) | -15% (63, 35%) | -41% (198, 25%) |
| sl50_tp50 | -63% (5695, 17%) | -19% (6363, 8%) | -15% (63, 40%) | -41% (198, 25%) |
| no_stop_tp100 | -60% (5695, 15%) | -20% (6363, 7%) | -12% (63, 32%) | -41% (198, 25%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 164628. Outcomes:

- missed_window: 103161
- low_liquidity: 30419
- proven_liquidity_gone: 14060
- no_momentum: 6410
- research_failed: 5686
- simulated failed buy: 2216
- proven_low_volume: 2069
- proven_price_collapsed_or_parabolic: 221
- proven: 198
- proven_no_uptrend: 94
- dip: 63
- research_passed: 31

Warning: 1354 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
