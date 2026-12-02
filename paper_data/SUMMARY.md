# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-02T05:49:34Z. Bankroll cash (research-selected trades): 422.4215512157308. Open positions: 25. Pools on watchlist: 45.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 27 | 30% | -21.2% | -46 to 4 | -578 |
| momentum, not picked | 4352 | 12% | -64.1% | -66 to -62 | -279287 |
| all momentum | 4379 | 12% | -63.8% | -66 to -62 | -279865 |
| control | 5195 | 6% | -19.4% | -20 to -18 | -101071 |
| dip buy | 48 | 27% | -13.3% | -30 to 4 | -641 |
| proven pools | 147 | 31% | -32.4% | -41 to -24 | -4777 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -64% (4358, 12%) | -19% (5195, 6%) | -13% (48, 27%) | -32% (147, 31%) |
| wide_sl50_tp100 | -64% (4358, 13%) | -20% (5195, 7%) | -13% (48, 31%) | -33% (147, 31%) |
| sl30_tp50 | -66% (4358, 14%) | -20% (5195, 7%) | -17% (48, 33%) | -32% (147, 31%) |
| sl50_tp50 | -66% (4358, 15%) | -20% (5195, 8%) | -18% (48, 38%) | -33% (147, 31%) |
| no_stop_tp100 | -64% (4358, 14%) | -20% (5195, 7%) | -12% (48, 31%) | -34% (147, 31%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 137032. Outcomes:

- missed_window: 87603
- low_liquidity: 24167
- proven_liquidity_gone: 11648
- no_momentum: 5253
- research_failed: 4363
- simulated failed buy: 1775
- proven_low_volume: 1739
- proven_price_collapsed_or_parabolic: 185
- proven: 147
- proven_no_uptrend: 77
- dip: 48
- research_passed: 27

Warning: 1089 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
