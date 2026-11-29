# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-11-29T23:05:13Z. Bankroll cash (research-selected trades): 465.8111361514294. Open positions: 12. Pools on watchlist: 32.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 26 | 31% | -20.4% | -45 to 5 | -534 |
| momentum, not picked | 4189 | 12% | -64.6% | -66 to -63 | -270955 |
| all momentum | 4215 | 12% | -64.3% | -66 to -63 | -271489 |
| control | 5035 | 6% | -19.4% | -20 to -18 | -98314 |
| dip buy | 48 | 27% | -13.3% | -30 to 4 | -641 |
| proven pools | 144 | 31% | -32.4% | -41 to -24 | -4687 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -64% (4194, 12%) | -19% (5035, 6%) | -13% (48, 27%) | -32% (144, 31%) |
| wide_sl50_tp100 | -64% (4194, 13%) | -20% (5035, 6%) | -13% (48, 31%) | -34% (144, 31%) |
| sl30_tp50 | -66% (4194, 14%) | -20% (5035, 7%) | -17% (48, 33%) | -33% (144, 31%) |
| sl50_tp50 | -66% (4194, 15%) | -20% (5035, 7%) | -18% (48, 38%) | -34% (144, 31%) |
| no_stop_tp100 | -64% (4194, 14%) | -20% (5035, 7%) | -12% (48, 31%) | -34% (144, 31%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 132385. Outcomes:

- missed_window: 84712
- low_liquidity: 23199
- proven_liquidity_gone: 11321
- no_momentum: 5087
- research_failed: 4193
- simulated failed buy: 1714
- proven_low_volume: 1688
- proven_price_collapsed_or_parabolic: 177
- proven: 144
- proven_no_uptrend: 76
- dip: 48
- research_passed: 26

Warning: 1058 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
