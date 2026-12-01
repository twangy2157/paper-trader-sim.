# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-01T02:46:22Z. Bankroll cash (research-selected trades): 422.4215512157308. Open positions: 26. Pools on watchlist: 100.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 27 | 30% | -21.2% | -46 to 4 | -578 |
| momentum, not picked | 4269 | 12% | -64.5% | -66 to -63 | -275926 |
| all momentum | 4296 | 12% | -64.3% | -66 to -62 | -276503 |
| control | 5122 | 6% | -19.4% | -20 to -18 | -99719 |
| dip buy | 48 | 27% | -13.3% | -30 to 4 | -641 |
| proven pools | 145 | 30% | -32.3% | -41 to -24 | -4691 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -64% (4275, 12%) | -19% (5122, 6%) | -13% (48, 27%) | -32% (145, 30%) |
| wide_sl50_tp100 | -64% (4275, 13%) | -20% (5122, 6%) | -13% (48, 31%) | -33% (145, 30%) |
| sl30_tp50 | -66% (4275, 14%) | -20% (5122, 7%) | -17% (48, 33%) | -32% (145, 31%) |
| sl50_tp50 | -66% (4275, 15%) | -20% (5122, 7%) | -18% (48, 38%) | -34% (145, 31%) |
| no_stop_tp100 | -64% (4275, 14%) | -20% (5122, 7%) | -12% (48, 31%) | -34% (145, 30%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 134891. Outcomes:

- missed_window: 86269
- low_liquidity: 23726
- proven_liquidity_gone: 11510
- no_momentum: 5180
- research_failed: 4281
- simulated failed buy: 1744
- proven_low_volume: 1704
- proven_price_collapsed_or_parabolic: 181
- proven: 145
- proven_no_uptrend: 76
- dip: 48
- research_passed: 27

Warning: 1075 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
