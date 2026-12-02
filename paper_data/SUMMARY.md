# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-02T02:05:37Z. Bankroll cash (research-selected trades): 422.4215512157308. Open positions: 11. Pools on watchlist: 17.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 27 | 30% | -21.2% | -46 to 4 | -578 |
| momentum, not picked | 4314 | 12% | -64.1% | -66 to -62 | -276746 |
| all momentum | 4341 | 12% | -63.8% | -66 to -62 | -277324 |
| control | 5167 | 6% | -19.3% | -20 to -18 | -100395 |
| dip buy | 48 | 27% | -13.3% | -30 to 4 | -641 |
| proven pools | 146 | 31% | -31.9% | -40 to -24 | -4677 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -64% (4320, 12%) | -19% (5167, 6%) | -13% (48, 27%) | -32% (146, 31%) |
| wide_sl50_tp100 | -64% (4320, 13%) | -20% (5167, 7%) | -13% (48, 31%) | -33% (146, 31%) |
| sl30_tp50 | -66% (4320, 14%) | -19% (5167, 7%) | -17% (48, 33%) | -32% (146, 32%) |
| sl50_tp50 | -66% (4320, 15%) | -20% (5167, 8%) | -18% (48, 38%) | -33% (146, 32%) |
| no_stop_tp100 | -64% (4320, 14%) | -20% (5167, 7%) | -12% (48, 31%) | -34% (146, 31%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 136277. Outcomes:

- missed_window: 87202
- low_liquidity: 23970
- proven_liquidity_gone: 11599
- no_momentum: 5216
- research_failed: 4319
- simulated failed buy: 1759
- proven_low_volume: 1729
- proven_price_collapsed_or_parabolic: 184
- proven: 147
- proven_no_uptrend: 77
- dip: 48
- research_passed: 27

Warning: 1082 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
