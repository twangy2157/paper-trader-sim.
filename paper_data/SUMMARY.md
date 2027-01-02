# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2027-01-02T08:25:31Z. Bankroll cash (research-selected trades): 199.4292815340729. Open positions: 16. Pools on watchlist: 46.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 39 | 26% | -20.4% | -39 to -2 | -801 |
| momentum, not picked | 7586 | 14% | -56.9% | -58 to -56 | -432488 |
| all momentum | 7625 | 14% | -56.7% | -58 to -55 | -433289 |
| control | 8208 | 7% | -18.7% | -19 to -18 | -154365 |
| dip buy | 77 | 26% | -12.3% | -26 to 1 | -956 |
| proven pools | 306 | 27% | -42.1% | -48 to -36 | -12906 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -57% (7604, 14%) | -19% (8208, 7%) | -12% (77, 26%) | -42% (306, 27%) |
| wide_sl50_tp100 | -57% (7604, 15%) | -19% (8208, 8%) | -10% (77, 31%) | -42% (306, 28%) |
| sl30_tp50 | -60% (7604, 16%) | -19% (8208, 8%) | -16% (77, 32%) | -43% (306, 28%) |
| sl50_tp50 | -59% (7604, 17%) | -19% (8208, 8%) | -15% (77, 38%) | -43% (306, 29%) |
| no_stop_tp100 | -57% (7604, 16%) | -19% (8208, 8%) | -10% (77, 31%) | -42% (306, 29%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 225640. Outcomes:

- missed_window: 139882
- low_liquidity: 43454
- proven_liquidity_gone: 20173
- no_momentum: 8263
- research_failed: 7591
- simulated failed buy: 2841
- proven_low_volume: 2587
- proven: 306
- proven_price_collapsed_or_parabolic: 298
- proven_no_uptrend: 129
- dip: 77
- research_passed: 39

Warning: 1705 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
