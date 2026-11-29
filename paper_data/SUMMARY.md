# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-11-29T23:36:12Z. Bankroll cash (research-selected trades): 365.8111361514294. Open positions: 15. Pools on watchlist: 31.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 26 | 31% | -20.4% | -45 to 5 | -534 |
| momentum, not picked | 4190 | 12% | -64.6% | -66 to -63 | -270995 |
| all momentum | 4216 | 12% | -64.3% | -66 to -63 | -271529 |
| control | 5037 | 6% | -19.4% | -20 to -18 | -98305 |
| dip buy | 48 | 27% | -13.3% | -30 to 4 | -641 |
| proven pools | 144 | 31% | -32.4% | -41 to -24 | -4687 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -64% (4195, 12%) | -19% (5037, 6%) | -13% (48, 27%) | -32% (144, 31%) |
| wide_sl50_tp100 | -64% (4195, 13%) | -20% (5037, 6%) | -13% (48, 31%) | -34% (144, 31%) |
| sl30_tp50 | -66% (4195, 14%) | -20% (5037, 7%) | -17% (48, 33%) | -33% (144, 31%) |
| sl50_tp50 | -66% (4195, 15%) | -20% (5037, 7%) | -18% (48, 38%) | -34% (144, 31%) |
| no_stop_tp100 | -64% (4195, 14%) | -20% (5037, 7%) | -12% (48, 31%) | -34% (144, 31%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 132500. Outcomes:

- missed_window: 84770
- low_liquidity: 23227
- proven_liquidity_gone: 11337
- no_momentum: 5088
- research_failed: 4197
- simulated failed buy: 1717
- proven_low_volume: 1691
- proven_price_collapsed_or_parabolic: 178
- proven: 144
- proven_no_uptrend: 76
- dip: 48
- research_passed: 27

Warning: 1059 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
