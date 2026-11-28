# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-11-28T21:37:31Z. Bankroll cash (research-selected trades): 512.7029228559132. Open positions: 27. Pools on watchlist: 49.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 24 | 33% | -20.1% | -46 to 6 | -487 |
| momentum, not picked | 4077 | 12% | -64.8% | -67 to -63 | -264508 |
| all momentum | 4101 | 12% | -64.5% | -66 to -63 | -264995 |
| control | 4876 | 6% | -19.5% | -21 to -18 | -95370 |
| dip buy | 48 | 27% | -13.3% | -30 to 4 | -641 |
| proven pools | 144 | 31% | -32.4% | -41 to -24 | -4686 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -65% (4080, 12%) | -19% (4876, 6%) | -13% (48, 27%) | -32% (144, 31%) |
| wide_sl50_tp100 | -64% (4080, 13%) | -20% (4876, 7%) | -13% (48, 31%) | -34% (144, 31%) |
| sl30_tp50 | -66% (4080, 14%) | -20% (4876, 7%) | -17% (48, 33%) | -33% (144, 31%) |
| sl50_tp50 | -66% (4080, 15%) | -20% (4876, 8%) | -18% (48, 38%) | -34% (144, 31%) |
| no_stop_tp100 | -64% (4080, 14%) | -20% (4876, 7%) | -12% (48, 31%) | -34% (144, 31%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 130005. Outcomes:

- missed_window: 83379
- low_liquidity: 22718
- proven_liquidity_gone: 11101
- no_momentum: 4934
- research_failed: 4090
- simulated failed buy: 1668
- proven_low_volume: 1650
- proven_price_collapsed_or_parabolic: 173
- proven: 144
- proven_no_uptrend: 76
- dip: 48
- research_passed: 24

Warning: 1030 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
