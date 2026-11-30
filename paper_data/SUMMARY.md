# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-11-30T01:41:32Z. Bankroll cash (research-selected trades): 422.4215512157308. Open positions: 15. Pools on watchlist: 50.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 27 | 30% | -21.2% | -46 to 4 | -578 |
| momentum, not picked | 4208 | 12% | -64.5% | -66 to -63 | -271804 |
| all momentum | 4235 | 12% | -64.2% | -66 to -62 | -272382 |
| control | 5053 | 6% | -19.4% | -20 to -18 | -98534 |
| dip buy | 48 | 27% | -13.3% | -30 to 4 | -641 |
| proven pools | 144 | 31% | -32.4% | -41 to -24 | -4687 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -64% (4214, 12%) | -19% (5053, 6%) | -13% (48, 27%) | -32% (144, 31%) |
| wide_sl50_tp100 | -64% (4214, 13%) | -20% (5053, 6%) | -13% (48, 31%) | -34% (144, 31%) |
| sl30_tp50 | -66% (4214, 14%) | -20% (5053, 7%) | -17% (48, 33%) | -33% (144, 31%) |
| sl50_tp50 | -66% (4214, 15%) | -20% (5053, 7%) | -18% (48, 38%) | -34% (144, 31%) |
| no_stop_tp100 | -64% (4214, 14%) | -20% (5053, 7%) | -12% (48, 31%) | -34% (144, 31%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 132971. Outcomes:

- missed_window: 85038
- low_liquidity: 23326
- proven_liquidity_gone: 11390
- no_momentum: 5104
- research_failed: 4216
- simulated failed buy: 1726
- proven_low_volume: 1697
- proven_price_collapsed_or_parabolic: 179
- proven: 144
- proven_no_uptrend: 76
- dip: 48
- research_passed: 27

Warning: 1064 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
