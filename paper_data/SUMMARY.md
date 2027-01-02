# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2027-01-02T08:03:55Z. Bankroll cash (research-selected trades): 199.4292815340729. Open positions: 27. Pools on watchlist: 48.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 39 | 26% | -20.4% | -39 to -2 | -801 |
| momentum, not picked | 7582 | 14% | -57.0% | -58 to -56 | -432530 |
| all momentum | 7621 | 14% | -56.8% | -58 to -55 | -433331 |
| control | 8199 | 7% | -18.7% | -20 to -18 | -154230 |
| dip buy | 77 | 26% | -12.3% | -26 to 1 | -956 |
| proven pools | 306 | 27% | -42.1% | -48 to -36 | -12906 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -57% (7600, 14%) | -19% (8199, 7%) | -12% (77, 26%) | -42% (306, 27%) |
| wide_sl50_tp100 | -57% (7600, 15%) | -19% (8199, 8%) | -10% (77, 31%) | -42% (306, 28%) |
| sl30_tp50 | -60% (7600, 16%) | -19% (8199, 8%) | -16% (77, 32%) | -43% (306, 28%) |
| sl50_tp50 | -59% (7600, 17%) | -19% (8199, 8%) | -15% (77, 38%) | -43% (306, 29%) |
| no_stop_tp100 | -57% (7600, 16%) | -19% (8199, 8%) | -10% (77, 31%) | -42% (306, 29%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 225546. Outcomes:

- missed_window: 139813
- low_liquidity: 43446
- proven_liquidity_gone: 20162
- no_momentum: 8261
- research_failed: 7591
- simulated failed buy: 2840
- proven_low_volume: 2585
- proven: 306
- proven_price_collapsed_or_parabolic: 298
- proven_no_uptrend: 128
- dip: 77
- research_passed: 39

Warning: 1704 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
