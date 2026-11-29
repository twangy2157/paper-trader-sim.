# Paper trader summary

SIMULATION ONLY. No real trades.

Updated 2026-11-29T11:52:10Z. Bankroll cash (research-selected trades): 503.64224587371893. Open positions: 17. Pools on watchlist: 45.

| group | n | win | avg | CI | P&L $ |
|---|---|---|---|---|---|
| research-picked | 25 | 32% | -19.7% | -46 to 5 | -496 |
| momentum, not picked | 4164 | 12% | -64.5% | -66 to -63 | -268996 |
| all momentum | 4189 | 12% | -64.2% | -66 to -62 | -269493 |
| control | 4983 | 6% | -19.4% | -20 to -18 | -96998 |
| dip buy | 48 | 27% | -13.3% | -30 to 4 | -641 |
| proven pools | 144 | 31% | -32.4% | -41 to -24 | -4687 |

What-if exit rules on the SAME trades. Cells: avg return (trades, win rate).

| exit rule | momentum | control | dip | proven |
|---|---|---|---|---|
| base_sl30_tp100 | -64% (4168, 12%) | -19% (4983, 6%) | -13% (48, 27%) | -32% (144, 31%) |
| wide_sl50_tp100 | -64% (4168, 13%) | -20% (4983, 6%) | -13% (48, 31%) | -34% (144, 31%) |
| sl30_tp50 | -66% (4168, 14%) | -19% (4983, 7%) | -17% (48, 33%) | -33% (144, 31%) |
| sl50_tp50 | -66% (4168, 15%) | -20% (4983, 8%) | -18% (48, 38%) | -34% (144, 31%) |
| no_stop_tp100 | -64% (4168, 14%) | -20% (4983, 7%) | -12% (48, 31%) | -34% (144, 31%) |

Verdict: NOT ENOUGH DATA (need 30+ closed filter=1 trades and a CI above zero before believing anything).

Pools seen: 131683. Outcomes:

- missed_window: 84320
- low_liquidity: 23029
- proven_liquidity_gone: 11274
- no_momentum: 5039
- research_failed: 4169
- simulated failed buy: 1702
- proven_low_volume: 1680
- proven_price_collapsed_or_parabolic: 177
- proven: 144
- proven_no_uptrend: 76
- dip: 48
- research_passed: 25

Warning: 1050 judged pools had an unreadable mint/freeze value. Check mint_raw / freeze_raw in candidates.csv; the parsing may need fixing.
