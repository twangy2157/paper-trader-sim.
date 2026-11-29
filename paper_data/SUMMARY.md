# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-11-29T21:51:41Z. Bankroll cash (research-selected trades): 503.64224587371893. Open positions: 37. Pools on watchlist: 40.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 25 | 32% | -19.7% | -46 to 5 | -496 |
| momentum, not picked | 4175 | 12% | -64.6% | -66 to -63 | -269940 |
| all momentum | 4200 | 12% | -64.3% | -66 to -62 | -270437 |
| control | 5010 | 6% | -19.4% | -20 to -18 | -97540 |
| dip buy | 48 | 27% | -13.3% | -30 to 4 | -641 |
| proven pools | 144 | 31% | -32.4% | -41 to -24 | -4687 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -64% (4179, 12%) | -19% (5010, 6%) | -13% (48, 27%) | -32% (144, 31%) |
| wide_sl50_tp100 | -64% (4179, 13%) | -20% (5010, 6%) | -13% (48, 31%) | -34% (144, 31%) |
| sl30_tp50 | -66% (4179, 14%) | -19% (5010, 7%) | -17% (48, 33%) | -33% (144, 31%) |
| sl50_tp50 | -66% (4179, 15%) | -20% (5010, 7%) | -18% (48, 38%) | -34% (144, 31%) |
| no_stop_tp100 | -64% (4179, 14%) | -20% (5010, 7%) | -12% (48, 31%) | -34% (144, 31%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 132146. Outcomes:

- missed_window: 84565
- low_liquidity: 23156
- proven_liquidity_gone: 11298
- no_momentum: 5079
- research_failed: 4187
- simulated failed buy: 1710
- proven_low_volume: 1681
- proven_price_collapsed_or_parabolic: 177
- proven: 144
- proven_no_uptrend: 76
- dip: 48
- research_passed: 25

Warning: 1056 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
