# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-17T15:15:58Z. Bankroll cash (research-selected trades): 357.20648743230527. Open positions: 11. Pools on watchlist: 79.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 31 | 29% | -20.6% | -42 to 1 | -643 |
| momentum, not picked | 5655 | 14% | -60.8% | -62 to -59 | -344348 |
| all momentum | 5686 | 14% | -60.6% | -62 to -59 | -344991 |
| control | 6309 | 7% | -19.2% | -20 to -18 | -121659 |
| dip buy | 63 | 27% | -12.6% | -27 to 2 | -799 |
| proven pools | 197 | 24% | -40.5% | -48 to -33 | -8005 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -61% (5665, 14%) | -19% (6309, 7%) | -13% (63, 27%) | -41% (197, 24%) |
| wide_sl50_tp100 | -60% (5665, 15%) | -19% (6309, 7%) | -11% (63, 32%) | -41% (197, 25%) |
| sl30_tp50 | -63% (5665, 15%) | -19% (6309, 8%) | -15% (63, 35%) | -41% (197, 25%) |
| sl50_tp50 | -63% (5665, 17%) | -20% (6309, 8%) | -15% (63, 40%) | -41% (197, 25%) |
| no_stop_tp100 | -60% (5665, 15%) | -20% (6309, 7%) | -12% (63, 32%) | -41% (197, 25%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 162610. Outcomes:

- missed_window: 101613
- low_liquidity: 30204
- proven_liquidity_gone: 13909
- no_momentum: 6358
- research_failed: 5661
- simulated failed buy: 2202
- proven_low_volume: 2058
- proven_price_collapsed_or_parabolic: 220
- proven: 197
- proven_no_uptrend: 94
- dip: 63
- research_passed: 31

Warning: 1346 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
