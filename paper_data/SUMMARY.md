# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-02T03:09:45Z. Bankroll cash (research-selected trades): 422.4215512157308. Open positions: 29. Pools on watchlist: 36.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 27 | 30% | -21.2% | -46 to 4 | -578 |
| momentum, not picked | 4319 | 12% | -64.1% | -66 to -62 | -277180 |
| all momentum | 4346 | 12% | -63.8% | -66 to -62 | -277758 |
| control | 5172 | 6% | -19.3% | -20 to -18 | -100462 |
| dip buy | 48 | 27% | -13.3% | -30 to 4 | -641 |
| proven pools | 147 | 31% | -32.4% | -41 to -24 | -4777 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -64% (4325, 12%) | -19% (5172, 6%) | -13% (48, 27%) | -32% (147, 31%) |
| wide_sl50_tp100 | -64% (4325, 13%) | -20% (5172, 7%) | -13% (48, 31%) | -33% (147, 31%) |
| sl30_tp50 | -66% (4325, 14%) | -19% (5172, 7%) | -17% (48, 33%) | -32% (147, 31%) |
| sl50_tp50 | -66% (4325, 15%) | -20% (5172, 8%) | -18% (48, 38%) | -33% (147, 31%) |
| no_stop_tp100 | -64% (4325, 14%) | -20% (5172, 7%) | -12% (48, 31%) | -34% (147, 31%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 136451. Outcomes:

- missed_window: 87268
- low_liquidity: 24040
- proven_liquidity_gone: 11599
- no_momentum: 5227
- research_failed: 4337
- simulated failed buy: 1768
- proven_low_volume: 1729
- proven_price_collapsed_or_parabolic: 184
- proven: 147
- proven_no_uptrend: 77
- dip: 48
- research_passed: 27

Warning: 1086 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
