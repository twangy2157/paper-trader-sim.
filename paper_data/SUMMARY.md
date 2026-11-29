# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-11-29T00:09:53Z. Bankroll cash (research-selected trades): 503.64224587371893. Open positions: 18. Pools on watchlist: 43.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 25 | 32% | -19.7% | -46 to 5 | -496 |
| momentum, not picked | 4100 | 12% | -64.7% | -66 to -63 | -265505 |
| all momentum | 4125 | 12% | -64.4% | -66 to -63 | -266001 |
| control | 4904 | 6% | -19.5% | -21 to -18 | -96000 |
| dip buy | 48 | 27% | -13.3% | -30 to 4 | -641 |
| proven pools | 144 | 31% | -32.4% | -41 to -24 | -4686 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -65% (4104, 12%) | -19% (4904, 6%) | -13% (48, 27%) | -32% (144, 31%) |
| wide_sl50_tp100 | -64% (4104, 13%) | -20% (4904, 6%) | -13% (48, 31%) | -34% (144, 31%) |
| sl30_tp50 | -66% (4104, 14%) | -20% (4904, 7%) | -17% (48, 33%) | -33% (144, 31%) |
| sl50_tp50 | -66% (4104, 15%) | -20% (4904, 8%) | -18% (48, 38%) | -34% (144, 31%) |
| no_stop_tp100 | -64% (4104, 14%) | -20% (4904, 7%) | -12% (48, 31%) | -34% (144, 31%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 130495. Outcomes:

- missed_window: 83654
- low_liquidity: 22812
- proven_liquidity_gone: 11163
- no_momentum: 4958
- research_failed: 4108
- simulated failed buy: 1676
- proven_low_volume: 1658
- proven_price_collapsed_or_parabolic: 173
- proven: 144
- proven_no_uptrend: 76
- dip: 48
- research_passed: 25

Warning: 1034 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
