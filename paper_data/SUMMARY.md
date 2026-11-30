# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-11-30T01:52:11Z. Bankroll cash (research-selected trades): 422.4215512157308. Open positions: 14. Pools on watchlist: 52.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 27 | 30% | -21.2% | -46 to 4 | -578 |
| momentum, not picked | 4209 | 12% | -64.5% | -66 to -63 | -271905 |
| all momentum | 4236 | 12% | -64.2% | -66 to -62 | -272483 |
| control | 5055 | 6% | -19.4% | -20 to -18 | -98641 |
| dip buy | 48 | 27% | -13.3% | -30 to 4 | -641 |
| proven pools | 144 | 31% | -32.4% | -41 to -24 | -4687 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -64% (4215, 12%) | -19% (5055, 6%) | -13% (48, 27%) | -32% (144, 31%) |
| wide_sl50_tp100 | -64% (4215, 13%) | -20% (5055, 6%) | -13% (48, 31%) | -34% (144, 31%) |
| sl30_tp50 | -66% (4215, 14%) | -20% (5055, 7%) | -17% (48, 33%) | -33% (144, 31%) |
| sl50_tp50 | -66% (4215, 15%) | -20% (5055, 7%) | -18% (48, 38%) | -34% (144, 31%) |
| no_stop_tp100 | -64% (4215, 14%) | -20% (5055, 7%) | -12% (48, 31%) | -34% (144, 31%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 133013. Outcomes:

- missed_window: 85061
- low_liquidity: 23338
- proven_liquidity_gone: 11395
- no_momentum: 5104
- research_failed: 4217
- simulated failed buy: 1726
- proven_low_volume: 1697
- proven_price_collapsed_or_parabolic: 179
- proven: 145
- proven_no_uptrend: 76
- dip: 48
- research_passed: 27

Warning: 1064 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
