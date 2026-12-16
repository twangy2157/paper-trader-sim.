# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-16T06:31:10Z. Bankroll cash (research-selected trades): 357.20648743230527. Open positions: 22. Pools on watchlist: 46.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 31 | 29% | -20.6% | -42 to 1 | -643 |
| momentum, not picked | 5481 | 13% | -61.1% | -63 to -59 | -335387 |
| all momentum | 5512 | 13% | -60.9% | -62 to -59 | -336030 |
| control | 6165 | 7% | -19.3% | -20 to -18 | -119387 |
| dip buy | 63 | 27% | -12.6% | -27 to 2 | -799 |
| proven pools | 191 | 25% | -40.2% | -48 to -32 | -7696 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -61% (5491, 13%) | -19% (6165, 7%) | -13% (63, 27%) | -40% (191, 25%) |
| wide_sl50_tp100 | -61% (5491, 15%) | -19% (6165, 7%) | -11% (63, 32%) | -40% (191, 26%) |
| sl30_tp50 | -64% (5491, 15%) | -19% (6165, 8%) | -15% (63, 35%) | -40% (191, 26%) |
| sl50_tp50 | -63% (5491, 17%) | -20% (6165, 8%) | -15% (63, 40%) | -41% (191, 26%) |
| no_stop_tp100 | -61% (5491, 15%) | -20% (6165, 7%) | -12% (63, 32%) | -40% (191, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 158654. Outcomes:

- missed_window: 99233
- low_liquidity: 29389
- proven_liquidity_gone: 13568
- no_momentum: 6220
- research_failed: 5492
- simulated failed buy: 2145
- proven_low_volume: 2012
- proven_price_collapsed_or_parabolic: 218
- proven: 191
- proven_no_uptrend: 92
- dip: 63
- research_passed: 31

Warning: 1315 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
