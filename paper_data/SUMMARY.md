# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2027-01-02T10:13:31Z. Bankroll cash (research-selected trades): 199.4292815340729. Open positions: 23. Pools on watchlist: 51.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 39 | 26% | -20.4% | -39 to -2 | -801 |
| momentum, not picked | 7598 | 14% | -56.9% | -58 to -56 | -432921 |
| all momentum | 7637 | 14% | -56.7% | -58 to -55 | -433722 |
| control | 8227 | 7% | -18.7% | -20 to -18 | -154914 |
| dip buy | 77 | 26% | -12.3% | -26 to 1 | -956 |
| proven pools | 306 | 27% | -42.1% | -48 to -36 | -12906 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -57% (7616, 14%) | -19% (8227, 7%) | -12% (77, 26%) | -42% (306, 27%) |
| wide_sl50_tp100 | -57% (7616, 15%) | -19% (8227, 8%) | -10% (77, 31%) | -42% (306, 28%) |
| sl30_tp50 | -60% (7616, 16%) | -19% (8227, 8%) | -16% (77, 32%) | -43% (306, 28%) |
| sl50_tp50 | -59% (7616, 17%) | -19% (8227, 8%) | -15% (77, 38%) | -43% (306, 29%) |
| no_stop_tp100 | -56% (7616, 16%) | -19% (8227, 8%) | -10% (77, 31%) | -42% (306, 29%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 226015. Outcomes:

- missed_window: 140075
- low_liquidity: 43542
- proven_liquidity_gone: 20221
- no_momentum: 8279
- research_failed: 7612
- simulated failed buy: 2847
- proven_low_volume: 2589
- proven: 306
- proven_price_collapsed_or_parabolic: 298
- proven_no_uptrend: 129
- dip: 78
- research_passed: 39

Warning: 1709 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
