# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-11-28T23:03:39Z. Bankroll cash (research-selected trades): 412.70292285591324. Open positions: 20. Pools on watchlist: 32.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 24 | 33% | -20.1% | -46 to 6 | -487 |
| momentum, not picked | 4091 | 12% | -64.7% | -67 to -63 | -265242 |
| all momentum | 4115 | 12% | -64.5% | -66 to -63 | -265729 |
| control | 4894 | 6% | -19.5% | -21 to -18 | -95819 |
| dip buy | 48 | 27% | -13.3% | -30 to 4 | -641 |
| proven pools | 144 | 31% | -32.4% | -41 to -24 | -4686 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -65% (4094, 12%) | -19% (4894, 6%) | -13% (48, 27%) | -32% (144, 31%) |
| wide_sl50_tp100 | -64% (4094, 13%) | -20% (4894, 6%) | -13% (48, 31%) | -34% (144, 31%) |
| sl30_tp50 | -66% (4094, 14%) | -20% (4894, 7%) | -17% (48, 33%) | -33% (144, 31%) |
| sl50_tp50 | -66% (4094, 15%) | -20% (4894, 8%) | -18% (48, 38%) | -34% (144, 31%) |
| no_stop_tp100 | -64% (4094, 14%) | -20% (4894, 7%) | -12% (48, 31%) | -34% (144, 31%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 130302. Outcomes:

- missed_window: 83559
- low_liquidity: 22760
- proven_liquidity_gone: 11142
- no_momentum: 4948
- research_failed: 4100
- simulated failed buy: 1673
- proven_low_volume: 1654
- proven_price_collapsed_or_parabolic: 173
- proven: 144
- proven_no_uptrend: 76
- dip: 48
- research_passed: 25

Warning: 1032 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
