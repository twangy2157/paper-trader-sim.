# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-15T13:09:34Z. Bankroll cash (research-selected trades): 357.20648743230527. Open positions: 20. Pools on watchlist: 47.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 31 | 29% | -20.6% | -42 to 1 | -643 |
| momentum, not picked | 5447 | 13% | -61.3% | -63 to -60 | -334179 |
| all momentum | 5478 | 13% | -61.0% | -63 to -59 | -334821 |
| control | 6137 | 7% | -19.3% | -20 to -18 | -118964 |
| dip buy | 63 | 27% | -12.6% | -27 to 2 | -799 |
| proven pools | 190 | 25% | -40.4% | -48 to -33 | -7692 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -61% (5457, 13%) | -19% (6137, 7%) | -13% (63, 27%) | -40% (190, 25%) |
| wide_sl50_tp100 | -61% (5457, 15%) | -20% (6137, 7%) | -11% (63, 32%) | -41% (190, 26%) |
| sl30_tp50 | -64% (5457, 15%) | -19% (6137, 8%) | -15% (63, 35%) | -40% (190, 26%) |
| sl50_tp50 | -63% (5457, 16%) | -20% (6137, 8%) | -15% (63, 40%) | -41% (190, 26%) |
| no_stop_tp100 | -61% (5457, 15%) | -20% (6137, 7%) | -12% (63, 32%) | -41% (190, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 158038. Outcomes:

- missed_window: 98906
- low_liquidity: 29244
- proven_liquidity_gone: 13506
- no_momentum: 6193
- research_failed: 5454
- simulated failed buy: 2137
- proven_low_volume: 2005
- proven_price_collapsed_or_parabolic: 216
- proven: 191
- proven_no_uptrend: 92
- dip: 63
- research_passed: 31

Warning: 1311 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
