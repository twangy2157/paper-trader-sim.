# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-11-28T23:46:53Z. Bankroll cash (research-selected trades): 503.64224587371893. Open positions: 22. Pools on watchlist: 37.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 25 | 32% | -19.7% | -46 to 5 | -496 |
| momentum, not picked | 4095 | 12% | -64.7% | -66 to -63 | -265449 |
| all momentum | 4120 | 12% | -64.5% | -66 to -63 | -265946 |
| control | 4901 | 6% | -19.5% | -21 to -18 | -95884 |
| dip buy | 48 | 27% | -13.3% | -30 to 4 | -641 |
| proven pools | 144 | 31% | -32.4% | -41 to -24 | -4686 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -65% (4099, 12%) | -19% (4901, 6%) | -13% (48, 27%) | -32% (144, 31%) |
| wide_sl50_tp100 | -64% (4099, 13%) | -20% (4901, 6%) | -13% (48, 31%) | -34% (144, 31%) |
| sl30_tp50 | -66% (4099, 14%) | -20% (4901, 7%) | -17% (48, 33%) | -33% (144, 31%) |
| sl50_tp50 | -66% (4099, 15%) | -20% (4901, 8%) | -18% (48, 38%) | -34% (144, 31%) |
| no_stop_tp100 | -64% (4099, 14%) | -20% (4901, 7%) | -12% (48, 31%) | -34% (144, 31%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 130421. Outcomes:

- missed_window: 83613
- low_liquidity: 22796
- proven_liquidity_gone: 11154
- no_momentum: 4957
- research_failed: 4105
- simulated failed buy: 1673
- proven_low_volume: 1657
- proven_price_collapsed_or_parabolic: 173
- proven: 144
- proven_no_uptrend: 76
- dip: 48
- research_passed: 25

Warning: 1032 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
