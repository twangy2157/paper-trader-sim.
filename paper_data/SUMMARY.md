# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-18T10:34:37Z. Bankroll cash (research-selected trades): 357.20648743230527. Open positions: 11. Pools on watchlist: 41.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 31 | 29% | -20.6% | -42 to 1 | -643 |
| momentum, not picked | 5733 | 14% | -60.8% | -62 to -59 | -348842 |
| all momentum | 5764 | 14% | -60.5% | -62 to -59 | -349485 |
| control | 6417 | 7% | -19.1% | -20 to -18 | -123407 |
| dip buy | 63 | 27% | -12.6% | -27 to 2 | -799 |
| proven pools | 199 | 24% | -41.2% | -49 to -34 | -8206 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -61% (5743, 14%) | -19% (6417, 7%) | -13% (63, 27%) | -41% (199, 24%) |
| wide_sl50_tp100 | -60% (5743, 15%) | -19% (6417, 7%) | -11% (63, 32%) | -41% (199, 25%) |
| sl30_tp50 | -63% (5743, 15%) | -19% (6417, 8%) | -15% (63, 35%) | -41% (199, 25%) |
| sl50_tp50 | -63% (5743, 17%) | -19% (6417, 8%) | -15% (63, 40%) | -42% (199, 25%) |
| no_stop_tp100 | -60% (5743, 15%) | -20% (6417, 7%) | -12% (63, 32%) | -41% (199, 25%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 165964. Outcomes:

- missed_window: 103951
- low_liquidity: 30672
- proven_liquidity_gone: 14216
- no_momentum: 6465
- research_failed: 5738
- simulated failed buy: 2231
- proven_low_volume: 2079
- proven_price_collapsed_or_parabolic: 222
- proven: 201
- proven_no_uptrend: 95
- dip: 63
- research_passed: 31

Warning: 1360 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
