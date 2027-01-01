# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2027-01-01T05:02:26Z. Bankroll cash (research-selected trades): 232.0735663172266. Open positions: 15. Pools on watchlist: 42.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 38 | 26% | -20.1% | -39 to -2 | -768 |
| momentum, not picked | 7487 | 14% | -57.3% | -59 to -56 | -429572 |
| all momentum | 7525 | 14% | -57.1% | -58 to -56 | -430340 |
| control | 8101 | 7% | -18.8% | -20 to -18 | -152773 |
| dip buy | 77 | 26% | -12.3% | -26 to 1 | -956 |
| proven pools | 298 | 27% | -42.0% | -48 to -36 | -12540 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -57% (7504, 14%) | -19% (8101, 7%) | -12% (77, 26%) | -42% (298, 27%) |
| wide_sl50_tp100 | -57% (7504, 15%) | -19% (8101, 8%) | -10% (77, 31%) | -42% (298, 28%) |
| sl30_tp50 | -60% (7504, 16%) | -19% (8101, 8%) | -16% (77, 32%) | -42% (298, 28%) |
| sl50_tp50 | -60% (7504, 17%) | -19% (8101, 8%) | -15% (77, 38%) | -43% (298, 29%) |
| no_stop_tp100 | -57% (7504, 15%) | -19% (8101, 8%) | -10% (77, 31%) | -42% (298, 29%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 221469. Outcomes:

- missed_window: 137230
- low_liquidity: 42515
- proven_liquidity_gone: 19887
- no_momentum: 8150
- research_failed: 7495
- simulated failed buy: 2801
- proven_low_volume: 2558
- proven: 300
- proven_price_collapsed_or_parabolic: 291
- proven_no_uptrend: 127
- dip: 77
- research_passed: 38

Warning: 1680 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
