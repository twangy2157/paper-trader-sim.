# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-09T08:23:31Z. Bankroll cash (research-selected trades): 311.72122454484645. Open positions: 27. Pools on watchlist: 31.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 30 | 27% | -22.8% | -44 to -1 | -688 |
| momentum, not picked | 5012 | 13% | -62.0% | -64 to -60 | -310953 |
| all momentum | 5042 | 13% | -61.7% | -63 to -60 | -311641 |
| control | 5793 | 7% | -19.4% | -20 to -18 | -113045 |
| dip buy | 55 | 27% | -14.7% | -30 to 2 | -812 |
| proven pools | 171 | 27% | -39.1% | -47 to -31 | -6699 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -62% (5021, 13%) | -19% (5793, 7%) | -15% (55, 27%) | -39% (171, 27%) |
| wide_sl50_tp100 | -62% (5021, 14%) | -20% (5793, 7%) | -15% (55, 31%) | -39% (171, 27%) |
| sl30_tp50 | -64% (5021, 15%) | -20% (5793, 7%) | -16% (55, 36%) | -39% (171, 27%) |
| sl50_tp50 | -64% (5021, 16%) | -20% (5793, 8%) | -18% (55, 40%) | -39% (171, 28%) |
| no_stop_tp100 | -62% (5021, 15%) | -20% (5793, 7%) | -16% (55, 31%) | -40% (171, 27%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 149356. Outcomes:

- missed_window: 94272
- low_liquidity: 26962
- proven_liquidity_gone: 12778
- no_momentum: 5850
- research_failed: 5020
- simulated failed buy: 2002
- proven_low_volume: 1917
- proven_price_collapsed_or_parabolic: 205
- proven: 177
- proven_no_uptrend: 88
- dip: 55
- research_passed: 30

Warning: 1237 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
