# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-16T09:41:42Z. Bankroll cash (research-selected trades): 357.20648743230527. Open positions: 28. Pools on watchlist: 31.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 31 | 29% | -20.6% | -42 to 1 | -643 |
| momentum, not picked | 5514 | 13% | -61.0% | -63 to -59 | -336672 |
| all momentum | 5545 | 14% | -60.7% | -62 to -59 | -337314 |
| control | 6189 | 7% | -19.3% | -20 to -18 | -119769 |
| dip buy | 63 | 27% | -12.6% | -27 to 2 | -799 |
| proven pools | 191 | 25% | -40.2% | -48 to -32 | -7696 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -61% (5524, 14%) | -19% (6189, 7%) | -13% (63, 27%) | -40% (191, 25%) |
| wide_sl50_tp100 | -61% (5524, 15%) | -19% (6189, 7%) | -11% (63, 32%) | -40% (191, 26%) |
| sl30_tp50 | -64% (5524, 15%) | -19% (6189, 8%) | -15% (63, 35%) | -40% (191, 26%) |
| sl50_tp50 | -63% (5524, 17%) | -20% (6189, 8%) | -15% (63, 40%) | -41% (191, 26%) |
| no_stop_tp100 | -61% (5524, 15%) | -20% (6189, 7%) | -12% (63, 32%) | -40% (191, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 159323. Outcomes:

- missed_window: 99609
- low_liquidity: 29546
- proven_liquidity_gone: 13618
- no_momentum: 6248
- research_failed: 5526
- simulated failed buy: 2159
- proven_low_volume: 2021
- proven_price_collapsed_or_parabolic: 218
- proven: 192
- proven_no_uptrend: 92
- dip: 63
- research_passed: 31

Warning: 1320 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
