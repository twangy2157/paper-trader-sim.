# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-11-29T22:33:43Z. Bankroll cash (research-selected trades): 403.64224587371893. Open positions: 17. Pools on watchlist: 42.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 25 | 32% | -19.7% | -46 to 5 | -496 |
| momentum, not picked | 4181 | 12% | -64.6% | -66 to -63 | -270447 |
| all momentum | 4206 | 12% | -64.3% | -66 to -63 | -270943 |
| control | 5030 | 6% | -19.4% | -21 to -18 | -98149 |
| dip buy | 48 | 27% | -13.3% | -30 to 4 | -641 |
| proven pools | 144 | 31% | -32.4% | -41 to -24 | -4687 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -64% (4185, 12%) | -19% (5030, 6%) | -13% (48, 27%) | -32% (144, 31%) |
| wide_sl50_tp100 | -64% (4185, 13%) | -20% (5030, 6%) | -13% (48, 31%) | -34% (144, 31%) |
| sl30_tp50 | -66% (4185, 14%) | -20% (5030, 7%) | -17% (48, 33%) | -33% (144, 31%) |
| sl50_tp50 | -66% (4185, 15%) | -20% (5030, 7%) | -18% (48, 38%) | -34% (144, 31%) |
| no_stop_tp100 | -64% (4185, 14%) | -20% (5030, 7%) | -12% (48, 31%) | -34% (144, 31%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 132284. Outcomes:

- missed_window: 84657
- low_liquidity: 23184
- proven_liquidity_gone: 11307
- no_momentum: 5081
- research_failed: 4190
- simulated failed buy: 1712
- proven_low_volume: 1682
- proven_price_collapsed_or_parabolic: 177
- proven: 144
- proven_no_uptrend: 76
- dip: 48
- research_passed: 26

Warning: 1057 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
