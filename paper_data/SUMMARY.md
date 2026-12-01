# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-01T06:31:33Z. Bankroll cash (research-selected trades): 422.4215512157308. Open positions: 19. Pools on watchlist: 32.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 27 | 30% | -21.2% | -46 to 4 | -578 |
| momentum, not picked | 4302 | 12% | -64.2% | -66 to -62 | -276373 |
| all momentum | 4329 | 12% | -63.9% | -66 to -62 | -276951 |
| control | 5157 | 6% | -19.4% | -20 to -18 | -100252 |
| dip buy | 48 | 27% | -13.3% | -30 to 4 | -641 |
| proven pools | 145 | 30% | -32.3% | -41 to -24 | -4691 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -64% (4308, 12%) | -19% (5157, 6%) | -13% (48, 27%) | -32% (145, 30%) |
| wide_sl50_tp100 | -64% (4308, 13%) | -20% (5157, 6%) | -13% (48, 31%) | -33% (145, 30%) |
| sl30_tp50 | -66% (4308, 14%) | -20% (5157, 7%) | -17% (48, 33%) | -32% (145, 31%) |
| sl50_tp50 | -66% (4308, 15%) | -20% (5157, 7%) | -18% (48, 38%) | -34% (145, 31%) |
| no_stop_tp100 | -64% (4308, 14%) | -20% (5157, 7%) | -12% (48, 31%) | -34% (145, 30%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 136039. Outcomes:

- missed_window: 87044
- low_liquidity: 23938
- proven_liquidity_gone: 11579
- no_momentum: 5210
- research_failed: 4311
- simulated failed buy: 1754
- proven_low_volume: 1723
- proven_price_collapsed_or_parabolic: 182
- proven: 146
- proven_no_uptrend: 77
- dip: 48
- research_passed: 27

Warning: 1079 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
