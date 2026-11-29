# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-11-29T00:52:24Z. Bankroll cash (research-selected trades): 503.64224587371893. Open positions: 15. Pools on watchlist: 31.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 25 | 32% | -19.7% | -46 to 5 | -496 |
| momentum, not picked | 4105 | 12% | -64.7% | -66 to -63 | -265811 |
| all momentum | 4130 | 12% | -64.4% | -66 to -63 | -266307 |
| control | 4913 | 6% | -19.5% | -21 to -18 | -96062 |
| dip buy | 48 | 27% | -13.3% | -30 to 4 | -641 |
| proven pools | 144 | 31% | -32.4% | -41 to -24 | -4687 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -65% (4109, 12%) | -19% (4913, 6%) | -13% (48, 27%) | -32% (144, 31%) |
| wide_sl50_tp100 | -64% (4109, 13%) | -20% (4913, 6%) | -13% (48, 31%) | -34% (144, 31%) |
| sl30_tp50 | -66% (4109, 14%) | -20% (4913, 7%) | -17% (48, 33%) | -33% (144, 31%) |
| sl50_tp50 | -66% (4109, 15%) | -20% (4913, 8%) | -18% (48, 38%) | -34% (144, 31%) |
| no_stop_tp100 | -64% (4109, 14%) | -20% (4913, 7%) | -12% (48, 31%) | -34% (144, 31%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 130638. Outcomes:

- missed_window: 83746
- low_liquidity: 22827
- proven_liquidity_gone: 11184
- no_momentum: 4965
- research_failed: 4112
- simulated failed buy: 1678
- proven_low_volume: 1660
- proven_price_collapsed_or_parabolic: 173
- proven: 144
- proven_no_uptrend: 76
- dip: 48
- research_passed: 25

Warning: 1035 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
