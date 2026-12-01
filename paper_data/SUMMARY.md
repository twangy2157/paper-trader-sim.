# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-01T02:03:13Z. Bankroll cash (research-selected trades): 422.4215512157308. Open positions: 9. Pools on watchlist: 96.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 27 | 30% | -21.2% | -46 to 4 | -578 |
| momentum, not picked | 4267 | 12% | -64.5% | -66 to -63 | -275816 |
| all momentum | 4294 | 12% | -64.3% | -66 to -62 | -276394 |
| control | 5120 | 6% | -19.4% | -20 to -18 | -99695 |
| dip buy | 48 | 27% | -13.3% | -30 to 4 | -641 |
| proven pools | 145 | 30% | -32.3% | -41 to -24 | -4691 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -64% (4273, 12%) | -19% (5120, 6%) | -13% (48, 27%) | -32% (145, 30%) |
| wide_sl50_tp100 | -64% (4273, 13%) | -20% (5120, 6%) | -13% (48, 31%) | -33% (145, 30%) |
| sl30_tp50 | -66% (4273, 14%) | -20% (5120, 7%) | -17% (48, 33%) | -32% (145, 31%) |
| sl50_tp50 | -66% (4273, 15%) | -20% (5120, 7%) | -18% (48, 38%) | -34% (145, 31%) |
| no_stop_tp100 | -64% (4273, 14%) | -20% (5120, 7%) | -12% (48, 31%) | -34% (145, 30%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 134682. Outcomes:

- missed_window: 86148
- low_liquidity: 23662
- proven_liquidity_gone: 11510
- no_momentum: 5170
- research_failed: 4270
- simulated failed buy: 1741
- proven_low_volume: 1704
- proven_price_collapsed_or_parabolic: 181
- proven: 145
- proven_no_uptrend: 76
- dip: 48
- research_passed: 27

Warning: 1073 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
