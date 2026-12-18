# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-18T09:02:38Z. Bankroll cash (research-selected trades): 357.20648743230527. Open positions: 26. Pools on watchlist: 39.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 31 | 29% | -20.6% | -42 to 1 | -643 |
| momentum, not picked | 5720 | 14% | -60.7% | -62 to -59 | -347795 |
| all momentum | 5751 | 14% | -60.5% | -62 to -59 | -348438 |
| control | 6395 | 7% | -19.2% | -20 to -18 | -123049 |
| dip buy | 63 | 27% | -12.6% | -27 to 2 | -799 |
| proven pools | 199 | 24% | -41.2% | -49 to -34 | -8206 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -61% (5730, 14%) | -19% (6395, 7%) | -13% (63, 27%) | -41% (199, 24%) |
| wide_sl50_tp100 | -60% (5730, 15%) | -19% (6395, 7%) | -11% (63, 32%) | -41% (199, 25%) |
| sl30_tp50 | -63% (5730, 15%) | -19% (6395, 8%) | -15% (63, 35%) | -41% (199, 25%) |
| sl50_tp50 | -63% (5730, 17%) | -19% (6395, 8%) | -15% (63, 40%) | -42% (199, 25%) |
| no_stop_tp100 | -60% (5730, 15%) | -20% (6395, 7%) | -12% (63, 32%) | -41% (199, 25%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 165575. Outcomes:

- missed_window: 103699
- low_liquidity: 30614
- proven_liquidity_gone: 14168
- no_momentum: 6453
- research_failed: 5730
- simulated failed buy: 2228
- proven_low_volume: 2073
- proven_price_collapsed_or_parabolic: 221
- proven: 201
- proven_no_uptrend: 94
- dip: 63
- research_passed: 31

Warning: 1359 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
