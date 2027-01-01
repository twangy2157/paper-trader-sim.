# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2027-01-01T21:08:27Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 23. Pools on watchlist: 124.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 7542 | 14% | -57.1% | -58 to -56 | -431160 |
| all momentum | 7580 | 14% | -56.9% | -58 to -55 | -431928 |
| control | 8159 | 7% | -18.7% | -20 to -18 | -153383 |
| dip buy | 77 | 26% | -12.3% | -26 to 1 | -956 |
| proven pools | 304 | 27% | -42.1% | -48 to -36 | -12810 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -57% (7559, 14%) | -19% (8159, 7%) | -12% (77, 26%) | -42% (304, 27%) |
| wide_sl50_tp100 | -57% (7559, 15%) | -19% (8159, 8%) | -10% (77, 31%) | -42% (304, 28%) |
| sl30_tp50 | -60% (7559, 16%) | -19% (8159, 8%) | -16% (77, 32%) | -43% (304, 28%) |
| sl50_tp50 | -60% (7559, 17%) | -19% (8159, 8%) | -15% (77, 38%) | -43% (304, 29%) |
| no_stop_tp100 | -57% (7559, 15%) | -19% (8159, 8%) | -10% (77, 31%) | -42% (304, 29%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 223158. Outcomes:

- missed_window: 138202
- low_liquidity: 42905
- proven_liquidity_gone: 20037
- no_momentum: 8210
- research_failed: 7558
- simulated failed buy: 2827
- proven_low_volume: 2577
- proven: 304
- proven_price_collapsed_or_parabolic: 296
- proven_no_uptrend: 127
- dip: 77
- research_passed: 38

Warning: 1697 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
