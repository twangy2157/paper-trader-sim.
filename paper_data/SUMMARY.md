# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-08T18:09:46Z. Bankroll cash (research-selected trades): 346.7171027288113. Open positions: 9. Pools on watchlist: 19.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 29 | 28% | -22.4% | -44 to 0 | -653 |
| momentum, not picked | 4913 | 13% | -62.3% | -64 to -61 | -306711 |
| all momentum | 4942 | 13% | -62.1% | -64 to -60 | -307364 |
| control | 5698 | 6% | -19.4% | -20 to -18 | -111216 |
| dip buy | 55 | 27% | -14.7% | -30 to 2 | -812 |
| proven pools | 170 | 27% | -39.1% | -46 to -31 | -6663 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -62% (4921, 13%) | -19% (5698, 6%) | -15% (55, 27%) | -39% (170, 27%) |
| wide_sl50_tp100 | -62% (4921, 14%) | -20% (5698, 7%) | -15% (55, 31%) | -40% (170, 27%) |
| sl30_tp50 | -65% (4921, 15%) | -20% (5698, 7%) | -16% (55, 36%) | -39% (170, 28%) |
| sl50_tp50 | -64% (4921, 16%) | -20% (5698, 8%) | -18% (55, 40%) | -40% (170, 28%) |
| no_stop_tp100 | -62% (4921, 15%) | -20% (5698, 7%) | -16% (55, 31%) | -41% (170, 27%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 147505. Outcomes:

- missed_window: 93373
- low_liquidity: 26487
- proven_liquidity_gone: 12585
- no_momentum: 5745
- research_failed: 4919
- simulated failed buy: 1966
- proven_low_volume: 1893
- proven_price_collapsed_or_parabolic: 201
- proven: 170
- proven_no_uptrend: 82
- dip: 55
- research_passed: 29

Warning: 1210 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
