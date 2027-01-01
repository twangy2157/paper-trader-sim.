# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2027-01-01T10:40:01Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 24. Pools on watchlist: 40.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 7523 | 14% | -57.1% | -59 to -56 | -430394 |
| all momentum | 7561 | 14% | -56.9% | -58 to -56 | -431162 |
| control | 8139 | 7% | -18.7% | -20 to -18 | -153214 |
| dip buy | 77 | 26% | -12.3% | -26 to 1 | -956 |
| proven pools | 300 | 27% | -41.7% | -48 to -35 | -12546 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -57% (7540, 14%) | -19% (8139, 7%) | -12% (77, 26%) | -42% (300, 27%) |
| wide_sl50_tp100 | -57% (7540, 15%) | -19% (8139, 8%) | -10% (77, 31%) | -42% (300, 28%) |
| sl30_tp50 | -60% (7540, 16%) | -19% (8139, 8%) | -16% (77, 32%) | -42% (300, 28%) |
| sl50_tp50 | -60% (7540, 17%) | -19% (8139, 8%) | -15% (77, 38%) | -42% (300, 29%) |
| no_stop_tp100 | -57% (7540, 15%) | -19% (8139, 8%) | -10% (77, 31%) | -42% (300, 29%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 222370. Outcomes:

- missed_window: 137698
- low_liquidity: 42718
- proven_liquidity_gone: 19994
- no_momentum: 8193
- research_failed: 7535
- simulated failed buy: 2818
- proven_low_volume: 2575
- proven: 302
- proven_price_collapsed_or_parabolic: 295
- proven_no_uptrend: 127
- dip: 77
- research_passed: 38

Warning: 1690 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
