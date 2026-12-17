# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-12-17T17:37:12Z. Bankroll cash (research-selected trades): 357.20648743230527. Open positions: 13. Pools on watchlist: 54.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 31 | 29% | -20.6% | -42 to 1 | -643 |
| momentum, not picked | 5673 | 14% | -60.8% | -62 to -59 | -345280 |
| all momentum | 5704 | 14% | -60.6% | -62 to -59 | -345923 |
| control | 6335 | 7% | -19.2% | -20 to -18 | -122188 |
| dip buy | 63 | 27% | -12.6% | -27 to 2 | -799 |
| proven pools | 197 | 24% | -40.5% | -48 to -33 | -8005 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -61% (5683, 14%) | -19% (6335, 7%) | -13% (63, 27%) | -41% (197, 24%) |
| wide_sl50_tp100 | -60% (5683, 15%) | -19% (6335, 7%) | -11% (63, 32%) | -41% (197, 25%) |
| sl30_tp50 | -63% (5683, 15%) | -19% (6335, 8%) | -15% (63, 35%) | -41% (197, 25%) |
| sl50_tp50 | -63% (5683, 17%) | -20% (6335, 8%) | -15% (63, 40%) | -41% (197, 25%) |
| no_stop_tp100 | -60% (5683, 15%) | -20% (6335, 7%) | -12% (63, 32%) | -41% (197, 25%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 163250. Outcomes:

- missed_window: 102012
- low_liquidity: 30321
- proven_liquidity_gone: 13974
- no_momentum: 6386
- research_failed: 5679
- simulated failed buy: 2209
- proven_low_volume: 2063
- proven_price_collapsed_or_parabolic: 221
- proven: 197
- proven_no_uptrend: 94
- dip: 63
- research_passed: 31

Warning: 1349 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
