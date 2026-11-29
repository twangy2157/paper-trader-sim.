# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-11-29T11:09:23Z. Bankroll cash (research-selected trades): 503.64224587371893. Open positions: 28. Pools on watchlist: 34.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 25 | 32% | -19.7% | -46 to 5 | -496 |
| momentum, not picked | 4154 | 12% | -64.5% | -66 to -63 | -268437 |
| all momentum | 4179 | 12% | -64.3% | -66 to -63 | -268933 |
| control | 4972 | 6% | -19.4% | -20 to -18 | -96926 |
| dip buy | 48 | 27% | -13.3% | -30 to 4 | -641 |
| proven pools | 144 | 31% | -32.4% | -41 to -24 | -4687 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -64% (4158, 12%) | -19% (4972, 6%) | -13% (48, 27%) | -32% (144, 31%) |
| wide_sl50_tp100 | -64% (4158, 13%) | -20% (4972, 6%) | -13% (48, 31%) | -34% (144, 31%) |
| sl30_tp50 | -66% (4158, 14%) | -20% (4972, 7%) | -17% (48, 33%) | -33% (144, 31%) |
| sl50_tp50 | -66% (4158, 15%) | -20% (4972, 8%) | -18% (48, 38%) | -34% (144, 31%) |
| no_stop_tp100 | -64% (4158, 14%) | -20% (4972, 7%) | -12% (48, 31%) | -34% (144, 31%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 131548. Outcomes:

- missed_window: 84248
- low_liquidity: 23004
- proven_liquidity_gone: 11255
- no_momentum: 5032
- research_failed: 4166
- simulated failed buy: 1700
- proven_low_volume: 1673
- proven_price_collapsed_or_parabolic: 177
- proven: 144
- proven_no_uptrend: 76
- dip: 48
- research_passed: 25

Warning: 1049 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
