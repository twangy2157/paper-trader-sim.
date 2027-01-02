# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2027-01-02T18:35:54Z. Bankroll cash (research-selected trades): 199.4292815340729. Open positions: 15. Pools on watchlist: 69.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 39 | 26% | -20.4% | -39 to -2 | -801 |
| momentum, not picked | 7642 | 14% | -56.8% | -58 to -55 | -434936 |
| all momentum | 7681 | 14% | -56.6% | -58 to -55 | -435736 |
| control | 8281 | 7% | -18.7% | -19 to -18 | -155949 |
| dip buy | 78 | 26% | -12.3% | -25 to 1 | -966 |
| proven pools | 306 | 27% | -42.1% | -48 to -36 | -12906 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -57% (7660, 14%) | -19% (8281, 7%) | -12% (78, 26%) | -42% (306, 27%) |
| wide_sl50_tp100 | -57% (7660, 15%) | -19% (8281, 8%) | -10% (78, 31%) | -42% (306, 28%) |
| sl30_tp50 | -60% (7660, 16%) | -19% (8281, 8%) | -16% (78, 32%) | -43% (306, 28%) |
| sl50_tp50 | -59% (7660, 17%) | -19% (8281, 8%) | -15% (78, 37%) | -43% (306, 29%) |
| no_stop_tp100 | -56% (7660, 16%) | -19% (8281, 8%) | -10% (78, 31%) | -42% (306, 29%) |

Verdict: check the CI column: only a lower bound above 0 is evidence.

Pools seen: 228098. Outcomes:

- missed_window: 141469
- low_liquidity: 43928
- proven_liquidity_gone: 20403
- no_momentum: 8330
- research_failed: 7649
- simulated failed buy: 2860
- proven_low_volume: 2604
- proven: 309
- proven_price_collapsed_or_parabolic: 300
- proven_no_uptrend: 129
- dip: 78
- research_passed: 39

Warning: 1719 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
