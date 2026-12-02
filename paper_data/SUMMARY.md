# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-02T02:58:59Z. Bankroll cash (research-selected trades): 422.4215512157308. Open positions: 27. Pools on watchlist: 31.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 27 | 30% | -21.2% | -46 to 4 | -578 |
| momentum, not picked | 4317 | 12% | -64.1% | -66 to -62 | -277047 |
| all momentum | 4344 | 12% | -63.8% | -66 to -62 | -277624 |
| control | 5171 | 6% | -19.3% | -20 to -18 | -100457 |
| dip buy | 48 | 27% | -13.3% | -30 to 4 | -641 |
| proven pools | 147 | 31% | -32.4% | -41 to -24 | -4777 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -64% (4323, 12%) | -19% (5171, 6%) | -13% (48, 27%) | -32% (147, 31%) |
| wide_sl50_tp100 | -64% (4323, 13%) | -20% (5171, 7%) | -13% (48, 31%) | -33% (147, 31%) |
| sl30_tp50 | -66% (4323, 14%) | -19% (5171, 7%) | -17% (48, 33%) | -32% (147, 31%) |
| sl50_tp50 | -66% (4323, 15%) | -20% (5171, 8%) | -18% (48, 38%) | -33% (147, 31%) |
| no_stop_tp100 | -64% (4323, 14%) | -20% (5171, 7%) | -12% (48, 31%) | -34% (147, 31%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 136424. Outcomes:

- missed_window: 87255
- low_liquidity: 24034
- proven_liquidity_gone: 11599
- no_momentum: 5226
- research_failed: 4333
- simulated failed buy: 1765
- proven_low_volume: 1729
- proven_price_collapsed_or_parabolic: 184
- proven: 147
- proven_no_uptrend: 77
- dip: 48
- research_passed: 27

Warning: 1085 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
