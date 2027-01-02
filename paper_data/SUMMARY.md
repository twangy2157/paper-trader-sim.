# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2027-01-02T15:11:28Z. Bankroll cash (research-selected trades): 199.4292815340729. Open positions: 19. Pools on watchlist: 62.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 39 | 26% | -20.4% | -39 to -2 | -801 |
| momentum, not picked | 7627 | 14% | -56.9% | -58 to -55 | -434289 |
| all momentum | 7666 | 14% | -56.7% | -58 to -55 | -435090 |
| control | 8245 | 7% | -18.8% | -20 to -18 | -155359 |
| dip buy | 78 | 26% | -12.3% | -25 to 1 | -966 |
| proven pools | 306 | 27% | -42.1% | -48 to -36 | -12906 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -57% (7645, 14%) | -19% (8245, 7%) | -12% (78, 26%) | -42% (306, 27%) |
| wide_sl50_tp100 | -57% (7645, 15%) | -19% (8245, 8%) | -10% (78, 31%) | -42% (306, 28%) |
| sl30_tp50 | -60% (7645, 16%) | -19% (8245, 8%) | -16% (78, 32%) | -43% (306, 28%) |
| sl50_tp50 | -59% (7645, 17%) | -19% (8245, 8%) | -15% (78, 37%) | -43% (306, 29%) |
| no_stop_tp100 | -56% (7645, 16%) | -19% (8245, 8%) | -10% (78, 31%) | -42% (306, 29%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 226797. Outcomes:

- missed_window: 140534
- low_liquidity: 43714
- proven_liquidity_gone: 20315
- no_momentum: 8302
- research_failed: 7633
- simulated failed buy: 2852
- proven_low_volume: 2596
- proven: 306
- proven_price_collapsed_or_parabolic: 299
- proven_no_uptrend: 129
- dip: 78
- research_passed: 39

Warning: 1714 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
