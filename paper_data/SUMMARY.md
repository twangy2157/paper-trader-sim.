# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-11-30T00:18:12Z. Bankroll cash (research-selected trades): 365.8111361514294. Open positions: 20. Pools on watchlist: 45.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 26 | 31% | -20.4% | -45 to 5 | -534 |
| momentum, not picked | 4194 | 12% | -64.5% | -66 to -63 | -271013 |
| all momentum | 4220 | 12% | -64.3% | -66 to -63 | -271548 |
| control | 5043 | 6% | -19.4% | -20 to -18 | -98374 |
| dip buy | 48 | 27% | -13.3% | -30 to 4 | -641 |
| proven pools | 144 | 31% | -32.4% | -41 to -24 | -4687 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -64% (4199, 12%) | -19% (5043, 6%) | -13% (48, 27%) | -32% (144, 31%) |
| wide_sl50_tp100 | -64% (4199, 13%) | -20% (5043, 6%) | -13% (48, 31%) | -34% (144, 31%) |
| sl30_tp50 | -66% (4199, 14%) | -20% (5043, 7%) | -17% (48, 33%) | -33% (144, 31%) |
| sl50_tp50 | -66% (4199, 15%) | -20% (5043, 7%) | -18% (48, 38%) | -34% (144, 31%) |
| no_stop_tp100 | -64% (4199, 14%) | -20% (5043, 7%) | -12% (48, 31%) | -34% (144, 31%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 132637. Outcomes:

- missed_window: 84841
- low_liquidity: 23263
- proven_liquidity_gone: 11344
- no_momentum: 5093
- research_failed: 4207
- simulated failed buy: 1722
- proven_low_volume: 1694
- proven_price_collapsed_or_parabolic: 178
- proven: 144
- proven_no_uptrend: 76
- dip: 48
- research_passed: 27

Warning: 1060 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
