# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-17T01:32:38Z. Bankroll cash (research-selected trades): 357.20648743230527. Open positions: 24. Pools on watchlist: 27.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 31 | 29% | -20.6% | -42 to 1 | -643 |
| momentum, not picked | 5584 | 14% | -60.9% | -63 to -59 | -340626 |
| all momentum | 5615 | 14% | -60.7% | -62 to -59 | -341269 |
| control | 6245 | 7% | -19.2% | -20 to -18 | -120738 |
| dip buy | 63 | 27% | -12.6% | -27 to 2 | -799 |
| proven pools | 196 | 24% | -40.2% | -48 to -33 | -7905 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -61% (5594, 14%) | -19% (6245, 7%) | -13% (63, 27%) | -40% (196, 24%) |
| wide_sl50_tp100 | -61% (5594, 15%) | -19% (6245, 7%) | -11% (63, 32%) | -40% (196, 25%) |
| sl30_tp50 | -63% (5594, 15%) | -19% (6245, 8%) | -15% (63, 35%) | -40% (196, 25%) |
| sl50_tp50 | -63% (5594, 17%) | -20% (6245, 8%) | -15% (63, 40%) | -41% (196, 26%) |
| no_stop_tp100 | -61% (5594, 15%) | -20% (6245, 7%) | -12% (63, 32%) | -40% (196, 26%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 161098. Outcomes:

- missed_window: 100717
- low_liquidity: 29868
- proven_liquidity_gone: 13794
- no_momentum: 6299
- research_failed: 5598
- simulated failed buy: 2181
- proven_low_volume: 2039
- proven_price_collapsed_or_parabolic: 219
- proven: 196
- proven_no_uptrend: 93
- dip: 63
- research_passed: 31

Warning: 1334 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
