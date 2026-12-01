# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-01T06:09:39Z. Bankroll cash (research-selected trades): 422.4215512157308. Open positions: 25. Pools on watchlist: 44.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 27 | 30% | -21.2% | -46 to 4 | -578 |
| momentum, not picked | 4299 | 12% | -64.3% | -66 to -62 | -276652 |
| all momentum | 4326 | 12% | -64.0% | -66 to -62 | -277230 |
| control | 5149 | 6% | -19.4% | -20 to -18 | -100221 |
| dip buy | 48 | 27% | -13.3% | -30 to 4 | -641 |
| proven pools | 145 | 30% | -32.3% | -41 to -24 | -4691 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -64% (4305, 12%) | -19% (5149, 6%) | -13% (48, 27%) | -32% (145, 30%) |
| wide_sl50_tp100 | -64% (4305, 13%) | -20% (5149, 6%) | -13% (48, 31%) | -33% (145, 30%) |
| sl30_tp50 | -66% (4305, 14%) | -20% (5149, 7%) | -17% (48, 33%) | -32% (145, 31%) |
| sl50_tp50 | -66% (4305, 15%) | -20% (5149, 7%) | -18% (48, 38%) | -34% (145, 31%) |
| no_stop_tp100 | -64% (4305, 14%) | -20% (5149, 7%) | -12% (48, 31%) | -34% (145, 30%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 135931. Outcomes:

- missed_window: 86965
- low_liquidity: 23929
- proven_liquidity_gone: 11568
- no_momentum: 5208
- research_failed: 4308
- simulated failed buy: 1753
- proven_low_volume: 1720
- proven_price_collapsed_or_parabolic: 182
- proven: 146
- proven_no_uptrend: 77
- dip: 48
- research_passed: 27

Warning: 1079 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
