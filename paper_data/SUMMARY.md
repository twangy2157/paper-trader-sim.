# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2027-01-02T01:21:35Z. Bankroll cash (research-selected trades): 199.4292815340729. Open positions: 8. Pools on watchlist: 115.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 39 | 26% | -20.4% | -39 to -2 | -801 |
| momentum, not picked | 7569 | 14% | -57.0% | -58 to -56 | -432109 |
| all momentum | 7608 | 14% | -56.8% | -58 to -55 | -432910 |
| control | 8184 | 7% | -18.7% | -20 to -18 | -153827 |
| dip buy | 77 | 26% | -12.3% | -26 to 1 | -956 |
| proven pools | 304 | 27% | -42.1% | -48 to -36 | -12810 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -57% (7587, 14%) | -19% (8184, 7%) | -12% (77, 26%) | -42% (304, 27%) |
| wide_sl50_tp100 | -57% (7587, 15%) | -19% (8184, 8%) | -10% (77, 31%) | -42% (304, 28%) |
| sl30_tp50 | -60% (7587, 16%) | -19% (8184, 8%) | -16% (77, 32%) | -43% (304, 28%) |
| sl50_tp50 | -60% (7587, 17%) | -19% (8184, 8%) | -15% (77, 38%) | -43% (304, 29%) |
| no_stop_tp100 | -57% (7587, 16%) | -19% (8184, 8%) | -10% (77, 31%) | -42% (304, 29%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 224950. Outcomes:

- missed_window: 139484
- low_liquidity: 43263
- proven_liquidity_gone: 20136
- no_momentum: 8232
- research_failed: 7571
- simulated failed buy: 2835
- proven_low_volume: 2581
- proven: 306
- proven_price_collapsed_or_parabolic: 298
- proven_no_uptrend: 128
- dip: 77
- research_passed: 39

Warning: 1702 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
