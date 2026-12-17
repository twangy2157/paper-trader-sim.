# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-17T04:16:39Z. Bankroll cash (research-selected trades): 357.20648743230527. Open positions: 20. Pools on watchlist: 34.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 31 | 29% | -20.6% | -42 to 1 | -643 |
| momentum, not picked | 5611 | 13% | -60.9% | -62 to -59 | -342123 |
| all momentum | 5642 | 14% | -60.7% | -62 to -59 | -342766 |
| control | 6271 | 7% | -19.2% | -20 to -18 | -121207 |
| dip buy | 63 | 27% | -12.6% | -27 to 2 | -799 |
| proven pools | 196 | 24% | -40.2% | -48 to -33 | -7905 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -61% (5621, 14%) | -19% (6271, 7%) | -13% (63, 27%) | -40% (196, 24%) |
| wide_sl50_tp100 | -61% (5621, 15%) | -19% (6271, 7%) | -11% (63, 32%) | -40% (196, 25%) |
| sl30_tp50 | -63% (5621, 15%) | -19% (6271, 8%) | -15% (63, 35%) | -40% (196, 25%) |
| sl50_tp50 | -63% (5621, 17%) | -20% (6271, 8%) | -15% (63, 40%) | -41% (196, 26%) |
| no_stop_tp100 | -61% (5621, 15%) | -20% (6271, 7%) | -12% (63, 32%) | -40% (196, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 161757. Outcomes:

- missed_window: 101100
- low_liquidity: 30015
- proven_liquidity_gone: 13850
- no_momentum: 6324
- research_failed: 5621
- simulated failed buy: 2191
- proven_low_volume: 2051
- proven_price_collapsed_or_parabolic: 220
- proven: 197
- proven_no_uptrend: 94
- dip: 63
- research_passed: 31

Warning: 1340 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
