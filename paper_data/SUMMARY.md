# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2027-01-01T21:30:39Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 18. Pools on watchlist: 104.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 7551 | 14% | -57.1% | -59 to -56 | -431495 |
| all momentum | 7589 | 14% | -56.9% | -58 to -55 | -432263 |
| control | 8159 | 7% | -18.7% | -20 to -18 | -153383 |
| dip buy | 77 | 26% | -12.3% | -26 to 1 | -956 |
| proven pools | 304 | 27% | -42.1% | -48 to -36 | -12810 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -57% (7568, 14%) | -19% (8159, 7%) | -12% (77, 26%) | -42% (304, 27%) |
| wide_sl50_tp100 | -57% (7568, 15%) | -19% (8159, 8%) | -10% (77, 31%) | -42% (304, 28%) |
| sl30_tp50 | -60% (7568, 16%) | -19% (8159, 8%) | -16% (77, 32%) | -43% (304, 28%) |
| sl50_tp50 | -60% (7568, 17%) | -19% (8159, 8%) | -15% (77, 38%) | -43% (304, 29%) |
| no_stop_tp100 | -57% (7568, 15%) | -19% (8159, 8%) | -10% (77, 31%) | -42% (304, 29%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 223386. Outcomes:

- missed_window: 138395
- low_liquidity: 42935
- proven_liquidity_gone: 20037
- no_momentum: 8212
- research_failed: 7560
- simulated failed buy: 2828
- proven_low_volume: 2577
- proven: 304
- proven_price_collapsed_or_parabolic: 296
- proven_no_uptrend: 127
- dip: 77
- research_passed: 38

Warning: 1697 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
