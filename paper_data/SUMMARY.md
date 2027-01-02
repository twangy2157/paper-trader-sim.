# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2027-01-02T17:20:24Z. Bankroll cash (research-selected trades): 199.4292815340729. Open positions: 10. Pools on watchlist: 89.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 39 | 26% | -20.4% | -39 to -2 | -801 |
| momentum, not picked | 7637 | 14% | -56.8% | -58 to -55 | -434723 |
| all momentum | 7676 | 14% | -56.7% | -58 to -55 | -435523 |
| control | 8272 | 7% | -18.7% | -20 to -18 | -155804 |
| dip buy | 78 | 26% | -12.3% | -25 to 1 | -966 |
| proven pools | 306 | 27% | -42.1% | -48 to -36 | -12906 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -57% (7655, 14%) | -19% (8272, 7%) | -12% (78, 26%) | -42% (306, 27%) |
| wide_sl50_tp100 | -57% (7655, 15%) | -19% (8272, 8%) | -10% (78, 31%) | -42% (306, 28%) |
| sl30_tp50 | -60% (7655, 16%) | -19% (8272, 8%) | -16% (78, 32%) | -43% (306, 28%) |
| sl50_tp50 | -59% (7655, 17%) | -19% (8272, 8%) | -15% (78, 37%) | -43% (306, 29%) |
| no_stop_tp100 | -56% (7655, 16%) | -19% (8272, 8%) | -10% (78, 31%) | -42% (306, 29%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 227571. Outcomes:

- missed_window: 141075
- low_liquidity: 43855
- proven_liquidity_gone: 20367
- no_momentum: 8323
- research_failed: 7639
- simulated failed buy: 2857
- proven_low_volume: 2602
- proven: 307
- proven_price_collapsed_or_parabolic: 300
- proven_no_uptrend: 129
- dip: 78
- research_passed: 39

Warning: 1718 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
