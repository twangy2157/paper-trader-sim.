# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2027-01-02T09:29:59Z. Bankroll cash (research-selected trades): 199.4292815340729. Open positions: 23. Pools on watchlist: 34.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 39 | 26% | -20.4% | -39 to -2 | -801 |
| momentum, not picked | 7591 | 14% | -56.9% | -58 to -56 | -432553 |
| all momentum | 7630 | 14% | -56.7% | -58 to -55 | -433353 |
| control | 8219 | 7% | -18.7% | -20 to -18 | -154703 |
| dip buy | 77 | 26% | -12.3% | -26 to 1 | -956 |
| proven pools | 306 | 27% | -42.1% | -48 to -36 | -12906 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -57% (7609, 14%) | -19% (8219, 7%) | -12% (77, 26%) | -42% (306, 27%) |
| wide_sl50_tp100 | -57% (7609, 15%) | -19% (8219, 8%) | -10% (77, 31%) | -42% (306, 28%) |
| sl30_tp50 | -60% (7609, 16%) | -19% (8219, 8%) | -16% (77, 32%) | -43% (306, 28%) |
| sl50_tp50 | -59% (7609, 17%) | -19% (8219, 8%) | -15% (77, 38%) | -43% (306, 29%) |
| no_stop_tp100 | -56% (7609, 16%) | -19% (8219, 8%) | -10% (77, 31%) | -42% (306, 29%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 225868. Outcomes:

- missed_window: 139997
- low_liquidity: 43508
- proven_liquidity_gone: 20204
- no_momentum: 8275
- research_failed: 7602
- simulated failed buy: 2845
- proven_low_volume: 2588
- proven: 306
- proven_price_collapsed_or_parabolic: 298
- proven_no_uptrend: 129
- dip: 77
- research_passed: 39

Warning: 1709 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
