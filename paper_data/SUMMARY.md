# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-11-29T20:49:12Z. Bankroll cash (research-selected trades): 503.64224587371893. Open positions: 11. Pools on watchlist: 44.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 25 | 32% | -19.7% | -46 to 5 | -496 |
| momentum, not picked | 4172 | 12% | -64.5% | -66 to -63 | -269638 |
| all momentum | 4197 | 12% | -64.3% | -66 to -62 | -270134 |
| control | 5002 | 6% | -19.4% | -20 to -18 | -97487 |
| dip buy | 48 | 27% | -13.3% | -30 to 4 | -641 |
| proven pools | 144 | 31% | -32.4% | -41 to -24 | -4687 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -64% (4176, 12%) | -19% (5002, 6%) | -13% (48, 27%) | -32% (144, 31%) |
| wide_sl50_tp100 | -64% (4176, 13%) | -20% (5002, 6%) | -13% (48, 31%) | -34% (144, 31%) |
| sl30_tp50 | -66% (4176, 14%) | -20% (5002, 7%) | -17% (48, 33%) | -33% (144, 31%) |
| sl50_tp50 | -66% (4176, 15%) | -20% (5002, 7%) | -18% (48, 38%) | -34% (144, 31%) |
| no_stop_tp100 | -64% (4176, 14%) | -20% (5002, 7%) | -12% (48, 31%) | -34% (144, 31%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 131926. Outcomes:

- missed_window: 84454
- low_liquidity: 23090
- proven_liquidity_gone: 11298
- no_momentum: 5054
- research_failed: 4175
- simulated failed buy: 1704
- proven_low_volume: 1681
- proven_price_collapsed_or_parabolic: 177
- proven: 144
- proven_no_uptrend: 76
- dip: 48
- research_passed: 25

Warning: 1050 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
