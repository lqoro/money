# Trencher live report

Updated 2026-12-13T04:31:13Z (paper trading, never real money)

- Equity: $74.23 (-25.8% vs $100 start)
- Closed trades: 22, 3 wins
- Fees paid: $14.78 (axiom $2.81, network $9.18, pool $2.66), plus $4.15 lost to slippage
- New trades: WATCH-ONLY (scans and decides, buys nothing)
- Brain: subscription, claude-haiku-5-5 for routine calls, claude-opus-5-5 for the daily review; 240 routine calls and 0 plan-limit hits in 48h
- Watch log: 94 coins being followed, 3406 filed, 0 would-buys (6h follow, sampled every 2 min)

## Scorecard (after fees)
- 22 closed, 3 won (14%), net $-25.79
- Per trade (expectancy) $-1.17; avg win $+1.43, avg loss $-1.58
- Gross $-6.96; costs $18.83 (fees $14.66 + slippage $4.17), on top of a gross loss
- Give-back: peaked 1.36x on average, banked 0.86x
- Hit 1.5x+ and still closed red: 2
  - CPU peaked 1.63x, $-0.43  
    CA `5JbRYEz844bwnKbGx4dRHhrJ6zjrJ194CKdDXtzwgaXo`
  - FLOAT peaked 1.64x, $-0.76  
    CA `Bv1a7cEj5aRnJQhMw4kRQqAFesMSd5LwcDnUzq52BMmr`
- By exit:
  - time stop: 10, 1 won, net $-8.24, fees+slip $8.34, peak 1.22x → 0.87x
  - stop loss: 9, 0 won, net $-21.73, fees+slip $7.78, peak 1.08x → 0.65x
  - trailing stop: 2, 2 won, net $+4.21, fees+slip $2.04, peak 3.32x → 1.72x
  - other: 1, 0 won, net $-0.03, fees+slip $0.67, peak 1.4x → 0.99x

## Open positions
- none

## Recent trades
- 06:19Z CLOSE AAPLCAT -31% ($-3.14), fees $0.73  
  CA `GYKnd6jGUSQoBUnj6LdGCBtCWYDgr2Zd6QwNPcy5pump`
- 07:37Z BUY ANAKIN $10.01, fees $0.36  
  CA `8s4bNqEztH1JP7mkU747uMr7AckCQdiV47FDqYnDpump`
- 08:22Z SELL ANAKIN for $8.58, fees $0.34  
  CA `8s4bNqEztH1JP7mkU747uMr7AckCQdiV47FDqYnDpump`
- 08:22Z CLOSE ANAKIN -14% ($-1.43), fees $0.70  
  CA `8s4bNqEztH1JP7mkU747uMr7AckCQdiV47FDqYnDpump`
- 10:10Z BUY ANAKIN $10.00, fees $0.36  
  CA `8s4bNqEztH1JP7mkU747uMr7AckCQdiV47FDqYnDpump`
- 10:55Z SELL ANAKIN for $7.98, fees $0.33  
  CA `8s4bNqEztH1JP7mkU747uMr7AckCQdiV47FDqYnDpump`
- 10:56Z CLOSE ANAKIN -20% ($-2.02), fees $0.69  
  CA `8s4bNqEztH1JP7mkU747uMr7AckCQdiV47FDqYnDpump`
- 20:22Z BUY Slingoor $10.00, fees $0.39  
  CA `H4gHnZ3NCU7Z9XQwGX6YYJNyieGEW8pqwGRUcdSxpump`
- 20:24Z SELL Slingoor for $7.14, fees $0.34  
  CA `H4gHnZ3NCU7Z9XQwGX6YYJNyieGEW8pqwGRUcdSxpump`
- 20:25Z CLOSE Slingoor -29% ($-2.86), fees $0.74  
  CA `H4gHnZ3NCU7Z9XQwGX6YYJNyieGEW8pqwGRUcdSxpump`

## Last closes
- HYPERCHAN: -5% ($-0.49), time stop: 45 min and only 1.05x  
  CA `3ApVr1xphYMpi9dn3rpqU4hwvpmCQDVwxET1rdCDpump`
- PILLSEY: -31% ($-3.59), stop loss -20% hit (0.78x)  
  CA `J5jxG3PFaWpj6BLEQExyC6FSqSvaTKNdQ9G3sZwBpump`
- Leverhedge: -3% ($-0.32), time stop: 76 min and only 1.06x  
  CA `FWatMYieKhRuJ1yuTcmVG1njRhZWwqHwjR11pBympump`
- PAWCAT: +1% ($+0.07), time stop: 45 min and only 1.10x  
  CA `762ZqBCd5m2q3QJ5UPkFL5rqdEUeygNkfTZrpGEZpump`
- BLUE: -30% ($-2.98), stop loss -20% hit (0.78x)  
  CA `CPoGSmcjprCvzA2MFYLJMpQkGjmgVzKg4RVwMdrzpump`
- SIS: -31% ($-3.31), stop loss -20% hit (0.76x)  
  CA `FdKdpz11GsTofLaNiddrhxrsE4APZYSSfLFqQ9YKpump`
- AAPLCAT: -31% ($-3.14), stop loss -20% hit (0.76x)  
  CA `GYKnd6jGUSQoBUnj6LdGCBtCWYDgr2Zd6QwNPcy5pump`
- ANAKIN: -14% ($-1.43), time stop: 45 min and only 0.94x  
  CA `8s4bNqEztH1JP7mkU747uMr7AckCQdiV47FDqYnDpump`
- ANAKIN: -20% ($-2.02), time stop: 45 min and only 0.88x  
  CA `8s4bNqEztH1JP7mkU747uMr7AckCQdiV47FDqYnDpump`
- Slingoor: -29% ($-2.86), stop loss -20% hit (0.79x)  
  CA `H4gHnZ3NCU7Z9XQwGX6YYJNyieGEW8pqwGRUcdSxpump`

## Last scan
- 04:30Z: 4 coins, 4 with pairs, 1 passed the market filters, 1 researched

## Coins it looked at, and why it passed
- 04:30Z JEWDOLPH (MIGRATED, $68,635 mcap, $5,719 5m vol): REJECT, Top 10 hold 28.2% ex-pool (>25%) (V13)  
  CA `Fm7akP4m7Am6NrmzQL7esqYr2gGbv4W3mzF1wF7opump`
- 04:23Z Fatcoin (MIGRATED, $83,134 mcap, $4,217 5m vol): PASS at conviction 3, PASS: flow at 0.34x pace on a $4.2k 5m, the theme at 0.13x, and the biggest bundle at 5% over the line. Fatcoin's name is shared by 22 tokens and its 848M peak doesn't fit an 83k coin. Let it go (V1, V6, V13).  
  CA `593oJpmpSuZX6eEiHURRQfkWVnRiMa8QLezgwFhQSTNK`
- 04:19Z CRAP (DIP, $51,036 mcap, $2,172 5m vol): REJECT, Top 10 hold 27.9% ex-pool (>25%) (V13)  
  CA `98nFrkJZYBLW6g6HJJEKdLoj7tZWsCVdKcf6D74wpump`
- 04:19Z runner (FINAL_STRETCH, $12,029 mcap, $4,003 5m vol): PASS at conviction 4, PASS — runners.bid ($runner) is one of 18 copies of the "runner" word, its 5m flow is $4k (under the $10k bar), top 10 hold 24% ex-pool, the site is 0.8 days old and doesn't show this CA, and there's no catalyst. Blocker: thin flow in a copy field with no story (V1, V3, V6, V13).  
  CA `Fq75xU9oxK83w5u1S6XGMgS2yPbsHZcYvHGSj5efpump`
- 04:19Z João (DIP, $92,740 mcap, $13,796 5m vol): REJECT, Dip with fading attention is a falling knife, not a dip (5m at 0.40x the hour's pace, under 0.6x)  
  CA `DrrM7nxWwiGL7TSL3nUJbT9JGde6WQRVsXzZchxepump`
- 04:16Z Floor (DIP, $82,169 mcap, $5,094 5m vol): REJECT, Top 10 hold 33.7% ex-pool (>25%) (V13)  
  CA `8DTHTeyLoJ9Q6k41toibuj9VR1taYgy1rHKs6M6H28tM`
- 04:08Z BLOX (FINAL_STRETCH, $16,668 mcap, $19,756 5m vol): PASS at conviction 2, PASS: BLOX is 0.3h old, copy #18 of a 18-coin "blox" field, and the story is a two-hour-old Roblox betting site with no outside catalyst. Blocker: too new / vamp crowd. (V1, V3, V6)  
  CA `6nnv2Q6d5P3J4GLS74JW7r3CoA939w2qgMZZSyGCbLox`
- 04:01Z FAUCAT (DIP, $85,902 mcap, $4,754 5m vol): PASS at conviction 2, PASS: no catalyst, 19-copy vamp field, and the site points at a different project's CA (Heartbeat, not FAUCAT). Blocker: "no catalyst" on a bottom buy. (V3, V6, V13)  
  CA `AUNQGCVWy4kXuaYmrpx9qgNibc3Ze2fS5oPnUTQiDBEo`
- 04:00Z BTC (MIGRATED, $342,987 mcap, $4,504 5m vol): PASS at conviction 2, PASS: chasing at the high, flow below pace, and a 19-copy same-ticker field with a 0.2-day-old site that doesn't show this CA. (V1, V3, V6)  
  CA `647AbjEoCWNpC7cQemhfAFC2hUaXcZBZ9WX61WSJpump`
- 03:59Z xQc (MIGRATED, $299,504 mcap, $3,017 5m vol): REJECT, LP only 71% burned/locked (V2, V3, V6)  
  CA `7rrUHfQ2ZfDpHom65wDecGn2FZGUsZ4EZRPt5Jynpump`

## What its skips did next (last 48h)
A skip "ran" if the coin reached the first target (1.5x) from the skip price before a 20% drop, "dumped" if the drop came first. Sampled every 10 min, followed 6h.
- top 10 over 25%: blocked 55, ran 6, dumped 44, flat 1, open 4 (saving losses: keep it)
  - ran: DOTSPAD up to 1.78x  
    CA `GjQxGckbzUAzZijYkcG9AkqKp4rnX1b16TZfd39zdots`
  - ran: Punch up to 2.48x  
    CA `DYxN4rtm6pdVpW523M2Pn9Ero3Rm6Wu3ciN49BcRpump`
  - ran: ASI up to 1.86x  
    CA `BZQNgbagwYnEUQULeeD2oZJvUP6zivXqz5eC9skWYfTE`
- flow below pace: blocked 38, ran 6, dumped 26, flat 2, open 4 (saving losses: keep it)
  - ran: Minechy up to 1.92x  
    CA `38LpejtCWvS7vcVaZThmhewdTSfaxVuJNgDFf75spump`
  - ran: keith up to 1.79x  
    CA `jCuB5YTp3xjaMCGxJ2Yy7APg34QgvQQHQ9yn82Wpump`
  - ran: パンチ up to 1.51x  
    CA `7gMi7ypUFGjyEcydydprhKpMoP89xHxbQGMcoZfapump`
- too new / sniping: blocked 31, ran 5, dumped 26, flat 0, open 0 (saving losses: keep it)
  - ran: Jack up to 1.59x  
    CA `GV1fx5zP5HgJu3E5kXRQR5MHvbr4SH2Ek94t9QNEpump`
  - ran: TRUMPMAS up to 2.19x  
    CA `A7V9zY7bMo1W9Yqp1SV6S4P3GturWXs9zZVxXteMpump`
  - ran: Pablo up to 1.51x  
    CA `9TKhP1GyjztJucJNfzqEePMd7r2ffRemU8WfqWdupump`
- near the high / chasing: blocked 19, ran 3, dumped 13, flat 3, open 0 (saving losses: keep it)
  - ran: CASHPAD up to 1.62x  
    CA `A8SDL81gN17xM3gGJRBW8mUcBGvWTR7skANRLh1hkRim`
  - ran: MM up to 1.59x  
    CA `6i7uTfGPn92TPr6rixt1aHW6cdxT1V1WYsEds6cKqXMM`
  - ran: Obby up to 1.62x  
    CA `BPgHF78rieEpbXYfGeZAgqprmABYwfBcE65e4CgGpump`
- RugCheck danger: blocked 19, ran 3, dumped 14, flat 1, open 1 (saving losses: keep it)
  - ran: SMH up to 1.91x  
    CA `EemqQ1v6bo5yb7Fpxrv2LiuWXHrRYPk9fhT7Qppip37Q`
  - ran: BEATCAT up to 1.66x  
    CA `3k5WaAqRUMCieYMw4MCbGHS3WMu3FSJjmXJD2ty9pump`
  - ran: BITPENGU up to 1.55x  
    CA `F2h2yaWQzb9eFP4RAzrDmsQVNL9eDSLgfDSiLfuupump`
- bundles over the line: blocked 18, ran 2, dumped 16, flat 0, open 0 (saving losses: keep it)
  - ran: memecoins up to 1.6x  
    CA `Ais1D9iQ4EQ16pZYTdKVqX41bTNwhSw9dRT59CTJpump`
  - ran: pain up to 1.82x  
    CA `13BXomCJTE6Y6i2B9YGjmCfw4bzyuw1svSvTWetQpump`
- falling knife (code): blocked 16, ran 3, dumped 9, flat 1, open 3 (saving losses: keep it)
  - ran: パンチ up to 1.51x  
    CA `7gMi7ypUFGjyEcydydprhKpMoP89xHxbQGMcoZfapump`
  - ran: パンチ up to 1.72x  
    CA `23xY8hk7K7CY8fkXqdYrebGLPYbauDJ2YcmpTF6kpump`
  - ran: BEATCAT up to 1.66x  
    CA `3k5WaAqRUMCieYMw4MCbGHS3WMu3FSJjmXJD2ty9pump`
- dev share over 1%: blocked 10, ran 3, dumped 7, flat 0, open 0 (saving losses: keep it)
  - ran: DOUBLE up to 1.67x  
    CA `DVkaSUR2LJgvCwn8MTkHFSfpvxWReRwrMBuWrYLrpump`
  - ran: BITPENGU up to 1.55x  
    CA `F2h2yaWQzb9eFP4RAzrDmsQVNL9eDSLgfDSiLfuupump`
  - ran: CHEWNALD up to 2.11x  
    CA `AU54v1Ku7KCvRyMX5Zw3CCCAFKJgc5AZqYHH9Eugpump`
- other: blocked 9, ran 2, dumped 7, flat 0, open 0 (saving losses: keep it)
  - ran: BF up to 1.91x  
    CA `BDRvftTVRckjufGAaLP7yaF2sG85e5XQ8hwq1hipump`
  - ran: ezra up to 1.85x  
    CA `6QEZSPzzAU2pHhWbmJRohZG3VJiWJPiVUNM2C3L6pump`
- thin 5m volume: blocked 8, ran 0, dumped 4, flat 2, open 2 (saving losses: keep it)

## Daily review (2026-12-12, claude-opus-5-5)
Nothing shows a positive after-cost edge. All 192 settled coins averaged -11.5% net, and every setup and every stage is negative. Even before costs the simple plan loses about 2.3%, because only 23.4% of coins reach 1.5x before -20%. With a 9.2% round trip the plan needs about 42% of coins to hit 1.5x first just to break even. With n=192 the 95% band on the overall net is roughly ±4 points, so "it loses" is about as solid as this data gets. Every sub-bucket under ~30 coins (DIP at -7.9%, for example) can't be told apart from noise. Nobody can say whether the routine model's would-buys beat its passes: it made zero would-buys in 24h (would_buy n=0). The 83 coins it passed on did exactly as badly as the 108 checklist failures (-11.8% net each). The passed coins also ran less (hit 2x 15.7% vs 25.0%), so the brain is filtering out volatility in both directions, not finding winners.
- finding: The baseline loses and the cause is the payoff shape, not coin picking. All coins: n=192, ran 23.4%, dumped 71.4%, median peak 1.29x, net -11.5%, cost 9.2%. A 1.5x/-20% bracket at a 9.2% round trip breaks even only at a ~42% run rate, and even at zero cost it needs 28.6%.
- finding: Costs are the biggest single drag. On a $10 buy, about 9 points of the 11.5-point loss is round-trip cost, which matches the live record: $18.83 lost to fees vs $6.96 to price over 22 trades.
- finding: By setup, no bucket is positive. DIP: n=26, ran 26.9%, net -7.9% (gross about +1%, inside noise). MIGRATED: n=134, ran 23.9%, net -11.4%. FINAL_STRETCH: n=32, ran 18.8%, net -15.0%.
- finding: FINAL_STRETCH has the biggest gap between ran (18.8%) and hit-2x (31.2%), with median peak 1.54x. About 4 of 32 coins hit 2x after first touching -20%, so on this setup the -20% stop gets hit by normal swings before the move. n=32, so it's a hint, not a finding.
- finding: Brain passes vs checklist failures: brain_passed n=83, ran 22.9%, hit 2x 15.7%, median peak 1.24x, net -11.8%. checklist_failed n=108, ran 23.1%, hit 2x 25.0%, median peak 1.36x, net -11.8%. Same net; the brain's passes are just quieter coins.
- idea to test: FRESH_MIGRATION_TRAIL: setup=MIGRATED AND age_hours<1 AND 30k<=mcap<=60k AND checklist hard lines pass (rugcheck, bundles, dev, top10). Exit: sell half at 2x, trail the rest 35% off the high, hard floor -40%. Compare against the simple plan on the same coins. This is the only bucket the week's three biggest runners came from. Count the whole denominator and expect survivorship to eat it.
- idea to test: FS_WIDE_STOP: setup=FINAL_STRETCH, stop -35% instead of -20%, take profit 2x. It tests whether the 31.2% hit-2x vs 18.8% ran gap turns into net gain or just bigger losses. Throw it out if net stays below -5% at n>=100.
- idea to test: COST_GATE: only count coins where avg_cost_pct (estimated round trip) <= 5%. Run the simple plan's net in cost buckets (<5, 5–10, >10). If no bucket under 5% has a positive gross, no entry filter can save the strategy at $10 size.
- idea to test: SIZE_SENSITIVITY: recompute net at a $25 buy, if the cost model has a fixed fee part (priority/bribe). This shows whether losses come from fixed per-trade fees or from slippage that grows with size. Don't change the risk-per-conviction budget to chase it.
- idea to test: DIP_DEPTH: setup=DIP, split into drawdown 40–55% vs 55–75%, and require 5m volume >= 10k AND flow ratio (5m vs 1h pace) >= 1.0 AND buy ratio >= 0.55. DIP is the least-bad setup at n=26, so this checks whether attention filters lift it above zero gross.

## Rules it changed from results and skips
- 11-02 23:38Z tightened: DIP gate: flow at least 0.7x the hourly pace plus a printed higher low (DIPs 0 for 5 (-$6.70), every one bought before the higher low held (HEXN x2, SIS, Something, Leverhedge). The code line is now aligned to the owner's 0.7x.)
- 11-02 23:38Z dropped: Never-green cut at under 0.92x in the first 10 minutes (It works as a tighter stop than the owner's code-enforced 20%, which I was told not to set. Replaced by a thesis exit (sell when the printed higher low breaks) plus the existing time-based check at minute 10 (under 1.05x with flow under pace).)
- 11-02 23:38Z added: Thesis exit: sell when the printed higher low the entry rested on breaks (HEXN #2, SIS and AAPLCAT all broke the higher low first and then slid through the stop to -27% to -31%. This exit is set by structure, not by a percent.)
- 11-03 02:40Z tightened: Entries above ~$1M mcap (was capped at 7; now a probe at most, and only with a breakout printing) (10 trades above $1M: Something, CATBOT re-entry, FLOAT, HYPERCHAN x2, Leverhedge, PAWCAT, AAPLCAT, ANAKIN x2. Only one closed green, PAWCAT at +0.7%; the rest lost between -3% and -31%. Only FLOAT got past 1.3x, and it gave it all back. This goes below the owner's 7 floor for this band only. 10 samples with one scratch win is the strongest pattern in the book, and on a ~$74 wallet each of these was mostly fees. The floor still stands under $1M.)
- 11-03 02:40Z added: Buy close to the structure: entry within ~12% above the printed higher low, otherwise PASS 'mid-range' (The 20% stop is set by the owner, so I fix the entry instead. The 9 stop exits filled at -59, -38, -36, -27, -31, -30, -31, -31 and -29%, about -35% on average after fees and gaps. HEXN #2, with its invalidation 13% under entry, was the smallest of them. Entering near the level lets the thesis-break exit fire before the price gaps through the hard stop.)
- 11-03 02:40Z dropped: All retired fee/size/minimum-position fragments (The code fee check owns this now (target must pay 3x the round trip, round trip capped at 20% of the position), so per the owner's instruction these are no longer learned rules.)
- 11-03 05:41Z tightened: DIP flow gate set to ≥0.7x hourly pace (owner gate, also the code param) (DIPs 0 for 5, −$6.70. Falling-knife (code) skips: 30 blocked, 5 ran, 22 dumped. The owner's Oct 30 note sets 0.7x.)
- 11-03 05:41Z dropped: All retired fee/size/friction/minimum-position text (Code now enforces the fee check (target ≥3x round trip, round trip ≤20% of the position), so these notes are removed from the rules.)

## Recent lessons
- [2026-10-30 10:53] Expected: HYPERCHAN, the clean flow leader of the HYPE meta at about $2M, would break its 4-hour range and run toward $3M. What happened: it peaked at 1.18x, never broke out, and the 45-minute time stop sold it at 1.05x on market cap, which is still a 4.9% loss after fees. The shallow-band leader rule did its job (clean holders, real flow, no dump), so it stays. What failed was the clock: my written rule is to exit if still under 1.0x at 45 min, but this one closed green on market cap, and a 1.5x move on a $2M coin rarely happens in 45 minutes (V1 talks about small new pairs, V6 about $70k–$11M runners). Next time, for MIGRATED entries above about $1M that are holding their range, give the time stop more room (about 90 min) and still exit if price closes back under the range low. One flat scratch is a sample of one, not a reason to drop the setup.
- [2026-10-30 21:37] Expected PILLSEY, the flow leader in the pump.fun meta at $125k 5m, to break its $414k high toward 1.5x; it peaked at 1.32x, never reached initials, fell back through the -20% stop inside 18 minutes, and the half-hold on review only made the loss bigger (-31%). It sat about 20% under the high, so it passed my pullback rule, but I bought right after a +31% five-minute candle at 4.2x the hourly pace, which is chasing a spike, not buying a pullback (V1, V6), and it fits my "near-high skips mostly dump" data. Next time a coin that is up more than ~25% in the last 5 minutes counts as "chasing" even if it's 20% off the high: wait for that candle to retrace and a higher low to form. And once a trade has hit ~1.3x, an early-shakeout stop review sells all of it instead of trimming half.
- [2026-10-31 19:21] Expected: a clean DIP on the proven Leverhedge original (top 10 at 4.6%, a higher low holding, buys 0.73 of the 5m flow) would retest the $1.71M high, with initials at 1.5x (V1 big buys on a dip, V6/V13 clean holders). What happened: it peaked at 1.28x, just under my 1.3x break-even trigger, then faded, and I used the over-$1M extension to hold past 45 min. The time stop sold it at 76 min at 1.06x mcap, which came out -3.2% after fees. This confirms the time-stop rule and refines the extension: "green on mcap" now means at least 1.08x so the ~5.5% round trip is covered, otherwise exit at 45 min. One near-miss at 1.28x isn't enough data to lower the 1.3x break-even trigger.
- [2026-10-31 22:25] Expected: PAWCAT, the clean cat-meta flow leader 24% off its high, would break the $4.05M high toward ~$5M. What happened: it peaked at 1.11x, never got near the $4.05M break, and the 45-min time stop closed it flat (+$0.07). That fits my shallow-band cap and my "target at least 1.5x" rule: a $3M coin needing a high break plus extension was a slow 1.3–1.6x idea at best. So the rule stays and the stop worked as intended (V1). Next time, on $3M+ migrated coins, rate the trade on how far the first resistance is ($4.05M = 1.32x, under the 1.5x initials target), not on the extension past it, and PASS with blocker "target below initials" unless the break is already happening.
- [2026-11-01 03:30] Expected: BLUE, the flow leader in a 14-coin same-ticker field, would bounce off its 0.618 base 36.6% below the high. Instead it never went green (peak 0.99x), the stop review fired at 11 minutes, and I closed at −29.8%, worse than the −20% stop. That makes 6 of 6 stop reviews closing worse than the stop. This confirms two of my rules. "Confirm the entry": a fib touch with fading pace is a guess, not a printed higher low (V1, V6). "Stop review defaults to SELL": a probe that never went green should be sold at the stop with no review delay. A noted bundle cluster plus fading pace is a PASS, not a probe, because a 14-copy vamp field splits the crowd even for the leader (V1, V3).
- [2026-11-01 05:24] Expected: SIS, the original SpaceX "SI" rebrand coin, to bounce off a higher low at 0.000679 to 1.5x initials, with $42.5k on the 5m at 1.16x pace and clean holders. What happened: it peaked at 1.01x, broke the higher low within 11 minutes, and the stop review read narrative_dead and sold at −31% for −$3.31, which makes DIPs 0 for 5. This confirms my rules that a DIP needs a confirmed higher low and that stop reviews sell at once (V1). It also confirms that a story already half-priced at $760k after $3.2M of 24h volume is a crowd leaving, not arriving, so next time a DIP whose catalyst has already printed (a news rebrand) rates a probe at most until the reclaim above the pullback high prints (V1, V5).
- [2026-11-01 06:19] Expected AAPLCAT, 36% off its $1.8M high with a printed higher-low base, clean holders and $12.6k on the 5m, to retest the peak at about 1.57x. It peaked at 1.01x, broke the 0.000981 higher low, and the "unclear" stop review sold at −31% instead of −20%. That makes 7 of 7 stop reviews closing worse than the stop. This confirms my existing rules rather than adding a new one: the proven band needs 5m at or above the hourly pace and a meta with the crowd still arriving (V1, V6). I bought with pace under the hourly average and a cooling meta, so next time a band entry with flow below pace is a PASS (blocker "flow below pace"), not a probe, and a broken higher low sells right away.
- [2026-11-02 08:22] I expected ANAKIN, the clean 5m-volume leader 34% off its $6.05M high with a 63% buy share, to retest the high for about 1.5x. It never reached 1.05x, the time stop sold it at 0.95x on mcap, and fees plus slippage turned that into −14%. I took the buy share as the bounce and never saw a printed higher low, so the money shape was only half there. The lesson backs my existing rule, not a new ban: a buy share is not a higher low (V1 says big buys on a dip are bullish, but only once they hold a level). Next time a MIGRATED dip buy needs a printed higher low above the hourly low before entry, and the 45-minute time stop did its job by cutting it small.
- [2026-11-02 10:56] I re-entered ANAKIN at $4.49M expecting a breakout through the 0.0043 range high to carry toward a retest of the $6.05M peak. That target was only 1.35x away, so I sized it as a probe. It peaked at 1.08x, failed back into the range and hit the 45-minute time stop at 0.88x for −20%. This was my second loss on the same coin and it backs my existing re-entry rule rather than adding a new one: buying back a coin that already burned me needs it to reclaim its prior high (here the $6.05M peak) with flow at or above pace, and a range-high break 1.35x under that peak is a mid-range entry (V1 plan the exit, V6 only trade when everything lines up).
- [2026-11-02 20:25] I expected Slingoor, a clean MIGRATED leader with $25k of 5m flow at pace and a 0.77 buy share, to retest its $408k high from $304k. It never went green (0.98x peak) and hit the -20% stop in 2 minutes, a -$2.86 probe. My own thesis admitted there was no printed higher low after a peak only 6 minutes old, so this confirms the money-shape rule: buy share and flow are not structure (V1, V6). Next time a MIGRATED pullback with no higher low above the hourly low is a PASS with blocker "no higher low", not a probe. This is one loss, so it adds no new ban beyond the rule I already have.

## Meta right now
Not quiet: five coins clear the $10k 5m bar (CHEWNALD $20.4k, BLOX $18.9k, WCR $15.4k, UP $14.2k, Fatcoin $13.4k). The crawler's summary is off here: it says four, and its BITPENGU figures ($52k 5m, 0.2h old) don't match the array ($418k mcap, $9.3k 5m, 1.0h old), and BEPE, Floor and Cryptillion aren't in the array, so I'm not using them. The live meta is cat and animal puns (BITPENGU 95% buys, CTO 75%, Faucat 64%, Fatcoin 66%) plus Trump-name derivatives (CHEWNALD +727% in an hour, TRUMPMAS 81% buys but only $5.3k 5m), while the parent $TRUMP story is fading on dinner and record-low headlines, so the Trump-name trade only lives if its own volume does. Brand-new pump.fun and Meteora launches (WCR, BLOX, UP, all under an hour old, UP +9,702% in an hour) are attention churn with no narrative yet, and the death and junk names are dead (AMM -77%, Anticipate -88%, RAGEPROMPT -97% on $7 of 5m volume, entropy 0% buys). Setups to research, no entry: Fatcoin (the only migrated coin with $10k+ 5m and a cat-pun name; check it isn't a vamp of the original), CHEWNALD (the biggest real volume above $30k mcap; check original vs vamp), and BITPENGU only if it clears $10k 5m and reclaims a pullback that holds; CTO stays on watch until its 5m volume passes $10k. Holder, dev and bundle checks still run on each before any buy.

## Moving most in its scans, last 30 min (1h volume)
- João: $417,905 1h vol, $100,825 mcap, +175% 1h  
  CA `DrrM7nxWwiGL7TSL3nUJbT9JGde6WQRVsXzZchxepump`
- Fatcoin: $149,931 1h vol, $79,702 mcap, -34% 1h  
  CA `593oJpmpSuZX6eEiHURRQfkWVnRiMa8QLezgwFhQSTNK`
- TB: $123,546 1h vol, $1,900 mcap, -65% 1h  
  CA `7EP9isysHWtVJBAE1yN8kWwekXdk3qcnSyh9o7Vmpump`
- AMM: $104,435 1h vol, $3,426 mcap, -94% 1h  
  CA `7GyNaTLGakFdo9nPyFwSqsr371AsYZkNZQNYjSPwpump`
- BLOX: $79,610 1h vol, $16,668 mcap, +898% 1h  
  CA `6nnv2Q6d5P3J4GLS74JW7r3CoA939w2qgMZZSyGCbLox`
