# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-16T10:03:20Z. Bankroll cash (research-selected trades): 357.20648743230527. Open positions: 28. Pools on watchlist: 38.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 31 | 29% | -20.6% | -42 to 1 | -643 |
| momentum, not picked | 5517 | 13% | -61.0% | -63 to -59 | -336973 |
| all momentum | 5548 | 14% | -60.8% | -62 to -59 | -337615 |
| control | 6193 | 7% | -19.2% | -20 to -18 | -119740 |
| dip buy | 63 | 27% | -12.6% | -27 to 2 | -799 |
| proven pools | 191 | 25% | -40.2% | -48 to -32 | -7696 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -61% (5527, 14%) | -19% (6193, 7%) | -13% (63, 27%) | -40% (191, 25%) |
| wide_sl50_tp100 | -61% (5527, 15%) | -19% (6193, 7%) | -11% (63, 32%) | -40% (191, 26%) |
| sl30_tp50 | -64% (5527, 15%) | -19% (6193, 8%) | -15% (63, 35%) | -40% (191, 26%) |
| sl50_tp50 | -63% (5527, 17%) | -20% (6193, 8%) | -15% (63, 40%) | -41% (191, 26%) |
| no_stop_tp100 | -61% (5527, 15%) | -20% (6193, 7%) | -12% (63, 32%) | -40% (191, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 159383. Outcomes:

- missed_window: 99637
- low_liquidity: 29561
- proven_liquidity_gone: 13625
- no_momentum: 6251
- research_failed: 5530
- simulated failed buy: 2162
- proven_low_volume: 2021
- proven_price_collapsed_or_parabolic: 218
- proven: 192
- proven_no_uptrend: 92
- dip: 63
- research_passed: 31

Warning: 1321 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
