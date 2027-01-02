# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2027-01-02T15:22:11Z. Bankroll cash (research-selected trades): 199.4292815340729. Open positions: 23. Pools on watchlist: 62.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 39 | 26% | -20.4% | -39 to -2 | -801 |
| momentum, not picked | 7628 | 14% | -56.9% | -58 to -55 | -434391 |
| all momentum | 7667 | 14% | -56.7% | -58 to -55 | -435191 |
| control | 8246 | 7% | -18.8% | -20 to -18 | -155368 |
| dip buy | 78 | 26% | -12.3% | -25 to 1 | -966 |
| proven pools | 306 | 27% | -42.1% | -48 to -36 | -12906 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -57% (7646, 14%) | -19% (8246, 7%) | -12% (78, 26%) | -42% (306, 27%) |
| wide_sl50_tp100 | -57% (7646, 15%) | -19% (8246, 8%) | -10% (78, 31%) | -42% (306, 28%) |
| sl30_tp50 | -60% (7646, 16%) | -19% (8246, 8%) | -16% (78, 32%) | -43% (306, 28%) |
| sl50_tp50 | -59% (7646, 17%) | -19% (8246, 8%) | -15% (78, 37%) | -43% (306, 29%) |
| no_stop_tp100 | -56% (7646, 16%) | -19% (8246, 8%) | -10% (78, 31%) | -42% (306, 29%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 226846. Outcomes:

- missed_window: 140563
- low_liquidity: 43726
- proven_liquidity_gone: 20315
- no_momentum: 8307
- research_failed: 7634
- simulated failed buy: 2854
- proven_low_volume: 2596
- proven: 306
- proven_price_collapsed_or_parabolic: 299
- proven_no_uptrend: 129
- dip: 78
- research_passed: 39

Warning: 1715 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
