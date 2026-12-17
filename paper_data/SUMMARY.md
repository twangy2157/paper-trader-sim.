# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-17T00:05:41Z. Bankroll cash (research-selected trades): 357.20648743230527. Open positions: 11. Pools on watchlist: 28.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 31 | 29% | -20.6% | -42 to 1 | -643 |
| momentum, not picked | 5574 | 13% | -60.9% | -63 to -59 | -340009 |
| all momentum | 5605 | 14% | -60.7% | -62 to -59 | -340651 |
| control | 6237 | 7% | -19.2% | -20 to -18 | -120486 |
| dip buy | 63 | 27% | -12.6% | -27 to 2 | -799 |
| proven pools | 194 | 25% | -40.6% | -48 to -33 | -7900 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -61% (5584, 14%) | -19% (6237, 7%) | -13% (63, 27%) | -41% (194, 25%) |
| wide_sl50_tp100 | -61% (5584, 15%) | -19% (6237, 7%) | -11% (63, 32%) | -41% (194, 25%) |
| sl30_tp50 | -63% (5584, 15%) | -19% (6237, 8%) | -15% (63, 35%) | -41% (194, 25%) |
| sl50_tp50 | -63% (5584, 17%) | -20% (6237, 8%) | -15% (63, 40%) | -41% (194, 26%) |
| no_stop_tp100 | -61% (5584, 15%) | -20% (6237, 7%) | -12% (63, 32%) | -41% (194, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 160796. Outcomes:

- missed_window: 100567
- low_liquidity: 29798
- proven_liquidity_gone: 13757
- no_momentum: 6285
- research_failed: 5579
- simulated failed buy: 2175
- proven_low_volume: 2035
- proven_price_collapsed_or_parabolic: 218
- proven: 196
- proven_no_uptrend: 92
- dip: 63
- research_passed: 31

Warning: 1332 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
