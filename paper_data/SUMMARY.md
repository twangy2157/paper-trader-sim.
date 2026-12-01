# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-01T04:01:13Z. Bankroll cash (research-selected trades): 422.4215512157308. Open positions: 13. Pools on watchlist: 46.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 27 | 30% | -21.2% | -46 to 4 | -578 |
| momentum, not picked | 4282 | 12% | -64.4% | -66 to -63 | -276236 |
| all momentum | 4309 | 12% | -64.1% | -66 to -62 | -276813 |
| control | 5138 | 6% | -19.4% | -20 to -18 | -100062 |
| dip buy | 48 | 27% | -13.3% | -30 to 4 | -641 |
| proven pools | 145 | 30% | -32.3% | -41 to -24 | -4691 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -64% (4288, 12%) | -19% (5138, 6%) | -13% (48, 27%) | -32% (145, 30%) |
| wide_sl50_tp100 | -64% (4288, 13%) | -20% (5138, 6%) | -13% (48, 31%) | -33% (145, 30%) |
| sl30_tp50 | -66% (4288, 14%) | -20% (5138, 7%) | -17% (48, 33%) | -32% (145, 31%) |
| sl50_tp50 | -66% (4288, 15%) | -20% (5138, 7%) | -18% (48, 38%) | -34% (145, 31%) |
| no_stop_tp100 | -64% (4288, 14%) | -20% (5138, 7%) | -12% (48, 31%) | -34% (145, 30%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 135328. Outcomes:

- missed_window: 86598
- low_liquidity: 23801
- proven_liquidity_gone: 11520
- no_momentum: 5185
- research_failed: 4292
- simulated failed buy: 1748
- proven_low_volume: 1707
- proven_price_collapsed_or_parabolic: 181
- proven: 145
- proven_no_uptrend: 76
- dip: 48
- research_passed: 27

Warning: 1076 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
