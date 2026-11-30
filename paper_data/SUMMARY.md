# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-11-30T01:20:41Z. Bankroll cash (research-selected trades): 422.4215512157308. Open positions: 14. Pools on watchlist: 69.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 27 | 30% | -21.2% | -46 to 4 | -578 |
| momentum, not picked | 4207 | 12% | -64.5% | -66 to -63 | -271799 |
| all momentum | 4234 | 12% | -64.2% | -66 to -62 | -272376 |
| control | 5049 | 6% | -19.4% | -20 to -18 | -98505 |
| dip buy | 48 | 27% | -13.3% | -30 to 4 | -641 |
| proven pools | 144 | 31% | -32.4% | -41 to -24 | -4687 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -64% (4213, 12%) | -19% (5049, 6%) | -13% (48, 27%) | -32% (144, 31%) |
| wide_sl50_tp100 | -64% (4213, 13%) | -20% (5049, 6%) | -13% (48, 31%) | -34% (144, 31%) |
| sl30_tp50 | -66% (4213, 14%) | -20% (5049, 7%) | -17% (48, 33%) | -33% (144, 31%) |
| sl50_tp50 | -66% (4213, 15%) | -20% (5049, 7%) | -18% (48, 38%) | -34% (144, 31%) |
| no_stop_tp100 | -64% (4213, 14%) | -20% (5049, 7%) | -12% (48, 31%) | -34% (144, 31%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 132866. Outcomes:

- missed_window: 84969
- low_liquidity: 23310
- proven_liquidity_gone: 11377
- no_momentum: 5101
- research_failed: 4213
- simulated failed buy: 1725
- proven_low_volume: 1697
- proven_price_collapsed_or_parabolic: 179
- proven: 144
- proven_no_uptrend: 76
- dip: 48
- research_passed: 27

Warning: 1063 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
