# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2027-01-02T10:02:34Z. Bankroll cash (research-selected trades): 199.4292815340729. Open positions: 27. Pools on watchlist: 38.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 39 | 26% | -20.4% | -39 to -2 | -801 |
| momentum, not picked | 7595 | 14% | -56.9% | -58 to -55 | -432760 |
| all momentum | 7634 | 14% | -56.7% | -58 to -55 | -433561 |
| control | 8224 | 7% | -18.7% | -19 to -18 | -154799 |
| dip buy | 77 | 26% | -12.3% | -26 to 1 | -956 |
| proven pools | 306 | 27% | -42.1% | -48 to -36 | -12906 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -57% (7613, 14%) | -19% (8224, 7%) | -12% (77, 26%) | -42% (306, 27%) |
| wide_sl50_tp100 | -57% (7613, 15%) | -19% (8224, 8%) | -10% (77, 31%) | -42% (306, 28%) |
| sl30_tp50 | -60% (7613, 16%) | -19% (8224, 8%) | -16% (77, 32%) | -43% (306, 28%) |
| sl50_tp50 | -59% (7613, 17%) | -19% (8224, 8%) | -15% (77, 38%) | -43% (306, 29%) |
| no_stop_tp100 | -56% (7613, 16%) | -19% (8224, 8%) | -10% (77, 31%) | -42% (306, 29%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 225984. Outcomes:

- missed_window: 140059
- low_liquidity: 43536
- proven_liquidity_gone: 20214
- no_momentum: 8279
- research_failed: 7610
- simulated failed buy: 2847
- proven_low_volume: 2589
- proven: 306
- proven_price_collapsed_or_parabolic: 298
- proven_no_uptrend: 129
- dip: 78
- research_passed: 39

Warning: 1709 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
