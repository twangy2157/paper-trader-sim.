# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2027-01-01T22:47:27Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 11. Pools on watchlist: 98.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 7561 | 14% | -57.0% | -58 to -56 | -431870 |
| all momentum | 7599 | 14% | -56.8% | -58 to -55 | -432638 |
| control | 8169 | 7% | -18.7% | -19 to -18 | -153619 |
| dip buy | 77 | 26% | -12.3% | -26 to 1 | -956 |
| proven pools | 304 | 27% | -42.1% | -48 to -36 | -12810 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -57% (7578, 14%) | -19% (8169, 7%) | -12% (77, 26%) | -42% (304, 27%) |
| wide_sl50_tp100 | -57% (7578, 15%) | -19% (8169, 8%) | -10% (77, 31%) | -42% (304, 28%) |
| sl30_tp50 | -60% (7578, 16%) | -19% (8169, 8%) | -16% (77, 32%) | -43% (304, 28%) |
| sl50_tp50 | -60% (7578, 17%) | -19% (8169, 8%) | -15% (77, 38%) | -43% (304, 29%) |
| no_stop_tp100 | -57% (7578, 16%) | -19% (8169, 8%) | -10% (77, 31%) | -42% (304, 29%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 223867. Outcomes:

- missed_window: 138729
- low_liquidity: 43025
- proven_liquidity_gone: 20075
- no_momentum: 8220
- research_failed: 7565
- simulated failed buy: 2830
- proven_low_volume: 2579
- proven: 304
- proven_price_collapsed_or_parabolic: 298
- proven_no_uptrend: 127
- dip: 77
- research_passed: 38

Warning: 1698 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
