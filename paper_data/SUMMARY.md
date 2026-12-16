# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-16T10:35:33Z. Bankroll cash (research-selected trades): 357.20648743230527. Open positions: 24. Pools on watchlist: 24.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 31 | 29% | -20.6% | -42 to 1 | -643 |
| momentum, not picked | 5522 | 13% | -61.0% | -63 to -59 | -337281 |
| all momentum | 5553 | 14% | -60.8% | -62 to -59 | -337924 |
| control | 6202 | 7% | -19.2% | -20 to -18 | -119903 |
| dip buy | 63 | 27% | -12.6% | -27 to 2 | -799 |
| proven pools | 191 | 25% | -40.2% | -48 to -32 | -7696 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -61% (5532, 14%) | -19% (6202, 7%) | -13% (63, 27%) | -40% (191, 25%) |
| wide_sl50_tp100 | -61% (5532, 15%) | -19% (6202, 7%) | -11% (63, 32%) | -40% (191, 26%) |
| sl30_tp50 | -64% (5532, 15%) | -19% (6202, 8%) | -15% (63, 35%) | -40% (191, 26%) |
| sl50_tp50 | -63% (5532, 17%) | -20% (6202, 8%) | -15% (63, 40%) | -41% (191, 26%) |
| no_stop_tp100 | -61% (5532, 15%) | -20% (6202, 7%) | -12% (63, 32%) | -40% (191, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 159497. Outcomes:

- missed_window: 99708
- low_liquidity: 29574
- proven_liquidity_gone: 13643
- no_momentum: 6255
- research_failed: 5536
- simulated failed buy: 2163
- proven_low_volume: 2022
- proven_price_collapsed_or_parabolic: 218
- proven: 192
- proven_no_uptrend: 92
- dip: 63
- research_passed: 31

Warning: 1322 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
